# ADR 0004 — Human-approved AI tattoo-duration estimation

Status: Proposed / implementation not started
Date: 2026-11-23
Project: MakeMyRequest (TattooApply), staging branch `feat/mvp-02-07-implementation`

## Context and invariant

Clients submit a consultation or session request with free text, body area, style, width/height in cm, and up to 3 private reference images. The current React `Apply.tsx` first creates the request and THEN uploads reference files; therefore inference upon request creation would race pending attachments. Requests already have separate `new/in_review/needs_info/accepted/declined` business states. Accounts and per-artist ownership checks exist in `accounts.rs`.

**Security invariant:** the AI suggestion is NEVER visible to a client. A client can see ONLY a separately saved, explicitly artist-approved estimate. An accepted booking/request is NOT equivalent to approved estimate, and approval does not confirm appointment availability, dates, or price. If the artist withdraws approval, client visibility stops immediately.

## Decision

Keep the existing modular monolith: React/TypeScript front end; Rust/Axum API; SQLx/PostgreSQL; private file storage (PostgreSQL BYTEA staging or Cloudflare R2); Render services. Add `apps/api/src/estimation.rs` (or `estimation/mod.rs`) with clearly separated authorization, repository, provider adapter, normalization/calculation, and publication logic. No direct browser-to-model calls and no new microservice.

Use a multimodal model with image inputs, requesting *structured visual features* (outline/shading/fill/detail, likely color, visible complexity, ambiguity) plus the textual description. The model is not the final source of timing truth. A deterministic versioned calculator maps validated features plus stated dimensions/body placement and artist-specific parameters to a conservative range. The model may suggest a range for comparison but cannot override safeguards. Return an interval (minutes rounded to 30 minutes), reasons, uncertainties, flags for missing information, optional session count; allow `needs_artist_review`. Display "Ориентировочно; подтверждает мастер" (not a guarantee).

## User journeys

1. Client creates the request and uploads references as today; there is NO automatic inference in phase 1.
2. Artist opens their own inbox and presses "AI: оценить время"; API verifies ownership, optional AI-processing permission and request content, then creates an estimation run.
3. Artist UI polls for queued/running/completed/failed. AI draft is shown ONLY in the artist view. Artist can edit numeric range, explanation, session count, or explicitly mark "insufficient information".
4. Artist presses "Подтвердить и показать клиенту". API commits a separate published snapshot, approval actor and time, with optimistic locking.
5. The registered client, or an existing guest who has claimed the request via current signup flow, sees only the approved snapshot in their private request detail; not the AI analysis, prompt, unapproved draft, or raw images.
6. Artist can retract a published estimate or publish a newer revision. Record audit history.
7. After execution, artist records actual needle-work time, preparation/total appointment time and number of sessions. Use only aggregated deidentified outcomes for later calibration.

Phase 2 optional automatic trigger: add an authenticated/upload-token-backed request-finalization call AFTER uploads complete. Never trigger on initial POST because of upload race. Auto-trigger remains opt-in per artist and subject to privacy permission and rate limits.

## Storage: additive SQLx migration (proposed names)

- `estimation_runs`: `id UUID PK`, `request_id UUID FK ON DELETE CASCADE`, `artist_id UUID FK`, `status ('queued','running','succeeded','failed')`, `triggered_by UUID`, `input_fingerprint TEXT`, `model_id TEXT`, `prompt_version TEXT`, `calculator_version TEXT`, `features JSONB`, `ai_low_minutes INT`, `ai_high_minutes INT`, `warnings JSONB`, `failure_code TEXT`, `attempt_count INT`, `lease_until TIMESTAMPTZ`, `created_at/updated_at`. All artist-private; do not persist raw provider responses or prompts containing body images or contact data.
- `request_estimates`: `request_id UUID PK FK ON DELETE CASCADE`, `artist_id UUID FK`, `source_run_id UUID FK`, `draft_low_minutes INT`, `draft_high_minutes INT`, `draft_sessions INT`, `draft_note TEXT`, `published_low_minutes INT NULL`, `published_high_minutes INT NULL`, `published_sessions INT NULL`, `published_note TEXT NULL`, `published_at TIMESTAMPTZ NULL`, `approved_by UUID NULL`, `revision INT NOT NULL DEFAULT 0`, `updated_at`. `published_at IS NOT NULL` defines visibility; enforce positive ordered ranges and bounds via CHECKs.
- `estimate_events`: `id`, `request_id`, `actor_user_id`, `action`, `revision`, `snapshot JSONB`, `created_at` for audit; cascade with request deletion, avoid PII in events.
- `estimate_actuals`: `request_id`, `artist_id`, `needle_minutes`, `total_appointment_minutes`, `session_count`, `recorded_at`, `updated_at`; do not interpret full appointment time as needle-work time.
- `artist_estimation_settings` (or columns on `artists`): `artist_id PK`, `ai_enabled BOOL`, `auto_run BOOL DEFAULT false`, `time_buffer_minutes INT`, `duration_multiplier NUMERIC`, `updated_at`. Published results never change implicitly if settings change.
- `intake_requests.ai_processing_permitted BOOL DEFAULT false` if a distinct permission is chosen; retain a source/version for the privacy copy. Do not silently reuse contact consent as AI consent.

Indices: runs by `(artist_id, request_id, created_at DESC)`, queued jobs with partial index; unique active run per request via partial unique index for queued/running; event index by request/time. Ensure `artist_id` always derived from the authorized DB request, never accepted from client payload.

## API contracts (all /api/v1; proposal)

| Endpoint | Role | Response / behavior |
|---|---|---|
| `POST /artist/requests/:id/estimate-runs` | owning artist | `202 {run_id,status}`; idempotency/cooldown and quota |
| `GET /artist/requests/:id/estimate` | owning artist | full run state, private AI features/draft, published snapshot |
| `PATCH /artist/requests/:id/estimate` | owning artist | update draft range, note, sessions, `revision` |
| `POST /artist/requests/:id/estimate/publish` | owning artist | transactional copy of draft into published snapshot; revision check |
| `POST /artist/requests/:id/estimate/retract` | owning artist | clear published visibility, audit event |
| `PUT /artist/requests/:id/estimate/actuals` | owning artist | save separate observed timings |
| `GET /client/requests/:id/estimate` | owning/claimed client | approved snapshot only; `404` when absent/not published |

A new API field on the existing `/client/requests/:id` is acceptable ONLY if the SELECT and DTO are explicitly constrained to the approved snapshot; never serialize `request_estimates` wholesale. No unauthenticated `/artists/:slug/.../estimate` endpoint, no guest access through upload token.

## Processing and reliability

For MVP, an artist explicitly requests calculation, API writes `estimation_runs` in PostgreSQL and returns 202. A small in-process Rust worker scans queued/expired-lease jobs, claims with `FOR UPDATE SKIP LOCKED` and lease expiry, evaluates, persists the result, and handles bounded retry with exponential backoff. Keep one or a few concurrent calls, a per-artist/request rate cap, deadlines and a usage budget. Render Free may sleep; the UI must tolerate delayed work and manual retry, and leases recover after process restart. Do not rely on fire-and-forget `tokio::spawn` without a durable job record. A paid always-on worker is an option only if measured reliability needs it.

Provider adapter: server-only `AI_API_KEY`, `AI_MODEL`, `AI_ESTIMATOR_ENABLED`, optional spend controls. Decode the existing private attachments server-side, remove EXIF and resize/downsample if needed; submit only relevant reference images and a sanitized description, never name, email, contact channels, token, artist/client IDs. Never expose secrets via `VITE_*`. Constrain schema and output lengths; reject malformed/outlier responses; use bounded HTTP timeouts. Track error codes and aggregate token/cost metadata only. Treat model input and output as untrusted; reference images and descriptions may contain prompt injection.

Time calculation should distinguish estimated **needle work** versus **total appointment time** (prep, positioning, breaks). Require a meaningful size; if reference is not proportional to requested size or complexity is ambiguous, decrease confidence or ask the artist to request details. Avoid invented precision; establish empirical calibration on actual completed jobs. Never use an artificial '94% confidence' from the model.

## Privacy and authorization

- Separate transparent notice/permission for transfer of client text/images to an external AI provider; do not invoke AI when permission is missing. Verify GDPR legal basis, provider data-processing terms, regional settings and retention before real client use.
- The only image access to the provider is from Rust after ownership check. Protected originals remain private; avoid public URLs. Strip EXIF, limit payload and redact personal identifiers. Do not log prompts, files, tokens, or personally identifying content.
- Artist permissions checked for every estimate write and read; client reads must check `client_user_id` and `published_at` in SQL. Guest must claim through current registration workflow before viewing any result.
- Delete estimates, runs, actuals and audit events with the request according to product retention/deletion obligations; provider retention and backups need separate review.
- Feature flag defaults OFF. AI failure must not block ordinary requests, photos or manual decision-making.

## Acceptance criteria

1. An artist cannot read or change another artist's estimates, jobs or actuals.
2. Unpublished/draft/failed/withdrawn estimates are never visible to client or public callers, including via status serialization and old API paths.
3. Client sees only published ranges after claiming their own request, with correct values after reload.
4. Publish/retract are atomic and logged; concurrent edits cannot unintentionally publish an outdated draft.
5. Request creation and all file uploads work when AI provider is offline; inference is explicit to avoid reference-upload races.
6. Prompt/image injection, invalid schema, missing consent, oversized files, rate limits, retries and process restarts are tested.
7. Measured quality evaluated on consented historical or synthetic labeled cases (MAE, interval coverage, percentage of human overrides), across styles/sizes/placements before broader release.
8. Web typecheck/build, Rust fmt/clippy/test, migration up on disposable PostgreSQL, cross-role HTTP smoke, manual 320px/WebView tests and rollback strategy pass before staging/production rollout.

## Open decisions before implementation

- Which external AI provider/model and jurisdiction/data-processing terms are allowed?
- What exact consent copy covers processing client reference photos, and is consent optional?
- Artist-only manual run in MVP (recommended) vs after-finalization automatic run (phase 2)?
- Which output to publish: total appointment time or needle work? Recommendation: publish total appointment duration; track both privately.
