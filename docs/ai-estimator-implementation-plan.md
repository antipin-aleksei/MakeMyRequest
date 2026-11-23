# AI Tattoo Estimator — implementation plan

Status: planned, NOT IMPLEMENTED
Baseline: `feat/mvp-02-07-implementation`, React/Vite + Rust/Axum + SQLx/PostgreSQL + Render, 2026-11-23.
Product decision: **client sees only an explicitly artist-approved estimate.** Do not equate request status `accepted` with estimate publication.
Source of truth: [ADR 0004](adr/0004-ai-tattoo-estimator.md).

## Phase 0 — contract, UX and privacy prerequisites

- Decide whether to display total appointment duration (recommended) or needle-work time; retain both in stored actuals.
- Define clear voluntary AI processing notice and record request-level permission. No transfer of text/photo to model without opt-in.
- Confirm model/provider/data processing, retention, region, credentials and spending limits.
- Establish labeled consented/synthetic evaluation set across artistic styles, cover-ups, areas, dimensions and missing references; define baseline median absolute error, interval coverage and master-overrides metrics.
- Add ADR and feature flag `AI_ESTIMATOR_ENABLED=false` until QA passes.

**Done when:** reviewed schemas and wording exist, no new public data or AI traffic.

## Phase 1 — DB + authenticated server contracts (first coding PR)

Files: `apps/api/migrations/20261123xxxx_estimation.sql`, `apps/api/src/estimation.rs`, `apps/api/src/main.rs`, integration tests.
- Add run, estimate, approval history, actuals and artist settings storage from ADR 0004; additive migration with rollback instructions.
- Explicit user permission for model processing, default false on old requests.
- Dedicated artist-only and client-approved-only endpoints.
- Atomic approval/retraction with version check and immutable approval event; do not change `request_status` semantics.
- First implement a deterministic fake provider behind `AI_ESTIMATOR_ENABLED=false` for role and workflow tests.
- Add server tests for 404 on unpublished and cross-tenant attempts; guest reclaim through existing claim token; concurrency and deletes.

**Done when:** fake estimate can be created, edited and published; only correct client sees approved snapshot, and all existing tests remain valid.

## Phase 2 — model adapter and resilient job lifecycle

Files: `apps/api/src/estimation/provider.rs`, `worker.rs`, `calculator.rs`, `mod.rs`.
- Implement configurable server-side multimodal provider adapter and strict feature-output schema; never send client name, email or public image links.
- Pull and sanitize existing protected refs (0–3 images), resize and strip metadata; validate prompt and output.
- Use versioned deterministic duration calculator, half-hour rounding and guarded interval, flags for uncertainty.
- Manual artist-triggered run, `202` and polling. PostgreSQL-backed lease/retry, timeout, per-artist limit and spend cap; tolerate Render idle/restarts.
- Store model/prompt/calculator version, measured usage and error codes; no sensitive inputs in logs.
- Unit tests with provider mocks; stress malformed data, provider offline and late image upload.

**Done when:** complete AI draft can be produced on demand without blocking normal request submission and without client disclosure.

## Phase 3 — artist UI

Files: `apps/web/src/Dashboard.tsx`, `apps/web/src/api.ts`, new `EstimationCard.tsx`, translations `i18n.tsx`.
- In request detail show `Оценить с AI` action, progress/polling, errors/retry, data-missing hints.
- Show estimated time band and rationale strictly inside artist dashboard.
- Editable confirmed range (min/max), number of sessions and comment; explicit `Подтвердить и показать клиенту` and `Скрыть оценку` actions.
- Persist unsaved edits carefully; publish with expected revision to prevent stale approvals.
- Accessible narrow-phone layout, 320px/WebView, loading/failure states.

**Done when:** artist can review/update/publish/retract without exposing draft to clients.

## Phase 4 — client view and visibility verification

Files: `apps/web/src/Dashboard.tsx`, `apps/web/src/api.ts`, translations; Rust authorization tests.
- After approval show only approved total appointment range, count of sessions if available, plain-language disclaimer that the estimate is preliminary, and the artist's published note.
- If not approved, show no estimate/no inference state; guests without a claimed account cannot access.
- Withdrawn estimate disappears immediately on reload; if revision updated, only new published values appear.
- Do not confuse estimate approval with confirmed slot or price.

**Done when:** client sees correct value only after explicit artist publication; user roles cannot bypass by direct API call.

## Phase 5 — actuals, calibration and quality gate

- Add completion workflow in artist dashboard: actual needle and total duration, breaks/prep, number of sessions, revision/accuracy tracking.
- Start with per-artist configuration and light calibration only when sufficient actual cases exist; never auto-train from sensitive raw images.
- Compare intervals against actuals by style, size, location and artist; inspect systematic errors, high override rate, and fairness across bodies without making health claims.
- Validate model quality against a no-model baseline and mark low-confidence requests for human-only review.
- Monitoring: job error rate, latency, average cost/run, approval rate, override rate, privacy opt-ins (aggregate only).

**Done when:** quality and privacy reviews approve exposure beyond staging.

## Later, outside MVP

- Trigger after explicit `complete request upload` endpoint (not at request creation; current Apply uploads files after creating request).
- Optional AI-enabled artist pricing helper only after independent product decision; never derive prices from estimated time without artist-specific rates.
- Multi-session planning, individual calibration by artist, feedback-driven evaluation and maybe a dedicated job runner if Render Free sleep becomes a reliability blocker.

## Release sequence and QA

1. Commit feature changes on staging branch, keep production untouched.
2. Apply additive migrations on disposable PostgreSQL; test delete cascading and backfill defaults.
3. Run `npm --prefix apps/web run typecheck`, `npm --prefix apps/web run build`, `cargo fmt --manifest-path apps/api/Cargo.toml -- --check`, `cargo clippy --manifest-path apps/api/Cargo.toml --all-targets -- -D warnings`, `cargo test --manifest-path apps/api/Cargo.toml`.
4. Verify API smoke: two artists and two clients; guest upload/claim, cross-tenant denied, draft invisible, approval visible, retraction invisible, AI outage safe, deleted request removes estimate.
5. Deploy API before web with feature flag OFF; enable per test artist; check Render logs and metrics. No release claim until actual deploy status and HTTP checks are verified.
6. Rollback by disabling `AI_ESTIMATOR_ENABLED` and hiding UI; preserve additive tables for audit, no destructive down migration on production.

## Dependencies and acceptance before release

- Provider API key/config in Render API only; no `VITE_` credential.
- Legal/privacy review of third-party AI image processing and retention.
- Minimum user testing with tattoo artists to set realistic ranges.
- No claim of exact session duration or medical suitability from an image.
