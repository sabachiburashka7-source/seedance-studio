# Lepton (Seedance Studio)

AI video + image + ad generation app. Video page: Vivix W1.2 only (since 2026-12-10). Images: BytePlus Seedream 5.0 / GPT Image 2. Ads: Claude + gpt-image-2 + BytePlus Seedance 2.0.

## Files
- `server.js` — Node.js backend (no npm, built-in modules only)
- `seedance-studio.html` — Single-file frontend
- `package.json` — `{ "scripts": { "start": "node server.js" } }`
- `skills/*.md` — Claude system prompts loaded at boot (see Ads pipeline)
- `.gitignore` — ignores db.json, node_modules, files.zip

## Deployment
- **GitHub**: `sabachiburashka7-source/seedance-studio` (main branch)
- **Vercel**: auto-deploys on push (moved here after the Render account was suspended)
- **Vercel env vars**: `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, `BREVO_API_KEY`, `BREVO_SENDER_EMAIL`, `APP_URL`, `BYTEPLUS_API_KEY`, `ANTHROPIC_API_KEY`, `VIVIX_API_KEY` (optional — the Vivix W1.2 button only appears when it is set)
  (`FAL_API_KEY` is no longer read — the Topaz upscaler was removed; safe to delete from Vercel)

## Backend key details
- BytePlus API host: `ark.ap-southeast.bytepluses.com`
- Proxy strips `accept-encoding` header, sets `identity` to avoid gzip issues
- DB: Upstash Redis (REST API) with in-memory cache; falls back to `db.json` locally
- **`redisReady` safety flag**: only writes to Redis after confirmed load at boot (prevents data wipe on Redis hiccup). `redisCmd` rejects non-2xx HTTP and Upstash `error` JSON responses; `redisLoad` confirms null GET results with a one-shot retry before accepting "empty"
- **Empty-write refusal**: once `dbCacheKnownNonEmpty` is set (cache observed with users at least once this process), `saveDB` refuses to write back an empty users map to Redis and async-reloads from Redis to repair in-memory state. Catches any logic bug that would otherwise wipe everything
- **Library lives in PER-USER Redis keys**: `seedance_lib_<userId>` (not embedded in the main `seedance_db` key). Main key only holds users/sessions/balance/etc. so it stays well under Upstash's 10 MB SET limit even as libraries grow. `/library` GET/POST go through `loadUserLibrary` / `saveUserLibrary` helpers backed by a per-user `libCache`. On boot, `migrateLibrariesToOwnKeys()` moves any legacy `db.library[userId]` entries into per-user keys and strips them from the main key — idempotent
- **HTTP 413 on oversized library**: `saveUserLibrary` refuses payloads >10 MB (Upstash REST limit) and returns `{ ok: false, error: 'too_large' }`; the `/library` POST handler turns this into HTTP 413 with a human-readable message; the frontend `saveLib` stops retrying and shows a toast
- 12-second timeout on Redis HTTP requests; background retry loop every 10s up to 30 attempts
- Email: Brevo REST API (primary), Resend fallback (`api.resend.com`)
- `EMAIL_ENABLED` constant gates verification/forgot-password/login-block on either provider being configured (was previously gated only on `RESEND_KEY` — silently disabled verification on Brevo-only deployments)
- Temp video upload: litterbox.catbox.moe → tmpfiles.org fallback
- Server listens on `0.0.0.0`
- Root route strips query params (`?fbclid=` etc.) before matching `/`
- Health check at `/health` and `/healthz` returns `ok`
- Server only starts listening AFTER `initDB()` completes (no race on cold start)

## Auth endpoints
`/auth/register` `/auth/verify-email` `/auth/resend-verify` `/auth/forgot-password` `/auth/reset-password` `/auth/login` `/auth/logout` `/auth/me`

## Balance + promo
USD balance per user (legacy `credits` field auto-migrated by `migrateBalance()` at boot). Promo codes hard-coded in `PROMO_CODES` (single-use globally, tracked in `db.redeemedPromos`).
- `GET  /api/balance` — current balance
- `POST /api/deduct` `{ amount }` — gated charge before generation
- `POST /api/refund` `{ amount }` — credits user back when generation fails
- `POST /api/redeem-promo` `{ code }` — single-use promo redeem
There is no Stripe integration — payments live entirely on promo codes.

## Image generation (Seedream 5.0 via BytePlus)
- Endpoint: `POST /api/generate-image` (server-side `BYTEPLUS_API_KEY`, no user key)
- Three models in the picker: **Seedream 5.0** (lite), **Seedream 5.0 Pro**, **GPT Image 2**
- `IMG_MODEL_IDS` on the server maps friendly UI tags → real ModelArk IDs. Anything already a full ID (e.g. the ads pipeline's `seedream-4-5-251128`) passes straight through
  - `seedream-5-0-lite` → `seedream-5-0-260128`
  - `seedream-5-0-pro` → `dola-seedream-5-0-pro-260628` (the frontend sends the full ID directly)
- **Lite** quality: `low` → 2k output ($0.02 charged), `high` → 3k output ($0.08 charged). Ratios → size strings (e.g. `9:16`→`1512x2688` low, `2268x4032` high)
- **Pro** (`dola-seedream-5-0-pro-260628`) constraints — differs from lite, don't reuse the lite maps:
  - Only 1K / 1.5K / 2K tiers; explicit `WxH` must total 921,600–4,624,220 px (aspect ratio within 1/16–16). The lite `high` sizes (e.g. 2268x4032 = 9.1 MP) are **rejected**
  - `low` → 1.5K table (≤2.61 MP, BytePlus bills $0.045, we charge $0.05); `high` → 2K table (>2.61 MP, bills $0.09, we charge $0.10)
  - **No batch output** — `sequential_image_generation` (incl. `'disabled'`) must not be sent; `imgCount` is forced to 1
  - First reference image free, $0.003 each after
  - Pro-only extras not wired up yet: interactive editing (`<point>`/`<bbox>` prompt tags), `layer_decomposition`, `background: transparent`, `optimize_prompt_options.mode`

### What BytePlus actually bills (verified via Ark CLI, 2026-09-07)
The account pays public list price — no contract discount on any model.
- `seedream-5-0` (lite): **flat $0.035/image**, T2I and I2I alike. NOT tiered by size —
  the app's $0.02 low / $0.08 high split is a product decision, not a cost passthrough.
  Low is deliberately sold below cost; the user was asked and chose to keep it (2026-09-07)
- `dola-seedream-5-0-pro`: $0.045 (≤2.61 MP) / $0.09 (>2.61 MP), +$0.003 per extra reference image
- `seedream-4-5`: $0.04/image — **172 free images left on the account** (unused since ads moved to gpt-image-2)
- `dreamina-seedance-2-0`: $0.007/K output tokens (T2V/I2V), $0.0043/K (V2V) — matches the frontend's $7.00 / $4.30 per M
- Seedance 2.5 went GA and is wired into the app (see Video generation). As of the last
  Ark CLI check (2026-09-07) 2.5 / 2.0-fast / 2.0-mini were **not activated** on this
  account — re-check with `arkcli.cmd models list` before assuming 2.5 calls will succeed

### Ark CLI (BytePlus's own tool)
`@byteplus/ark-cli` is installed globally and logged in (enterprise SSO, ap-southeast-1,
pay-as-you-go). Its `arkcli-*` skills are installed too. Use it to check live model
availability, real prices, free quota and usage instead of guessing from docs:
`arkcli pricing models --modality ComputerVision`, `arkcli usage stats --start <YYYY-MM-DD> --by model`
(31-day max window), `arkcli usage balance --type free-quota --modality ComputerVision`.
Split-bill detail (`arkcli billing`) is NOT enabled on this account — derive spend from usage × unit price.
SSO tokens expire quickly; re-run `arkcli auth login` when a command reports it is logged out.
**On the user's machine, hand them `arkcli.cmd ...` — plain `arkcli` is blocked by PowerShell's execution policy.**
- Body accepts either legacy `imageBase64`/`imageMime` (single ref) or `images[]` (multi-ref)
- Multi-ref payload uses `image_urls`; single-ref uses `image`
- Response: Seedream returns a URL → server fetches the bytes and re-encodes as a base64 data URL before responding
- Up to 4 attempts with backoff on 429s and 150s timeouts

## Video generation (Seedance 2.0 / 2.5 via BytePlus) — no longer on the Video page, see Vivix below
- `POST /api/generate-video` → submits the task, returns `{ id, model, duration, ratio, resolution }`
- `GET  /api/video-task?id=<taskId>` → normalised `{ status, videoUrl, error, errorCode }`
- Both require a session. They replaced the old `/proxy/` passthrough for video — the
  BytePlus key never reaches the browser and the payload is validated per model.
  **The `/proxy/*` route still exists and is still unauthenticated** — nothing in the
  app uses it for video any more, so it can be locked down or dropped
- `VID_MODELS` on the server is the single source of truth per model. Picker tags →
  real IDs: `seedance-2-0` → `dreamina-seedance-2-0-260128`, `seedance-2-5` →
  `dreamina-seedance-2-5-260628`. Anything else falls back to 2.0
- **2.0 vs 2.5 differences (verified against BytePlus docs 2026-10-28) — do not mix these up:**
  - **Aspect ratio field renamed**: 2.0 takes `aspect_ratio`, 2.5 takes `ratio`. Sending
    the wrong one is the first thing to check if a model starts ignoring the ratio
  - **Duration**: 2.0 is 4–15s, 2.5 is 4–30s. Server clamps; the frontend slider's `max`
    follows the picker (`onVidModelChange`) and clamps the current value on switch
  - **2.5 infers the task type from prompt intent.** If it decides the task is "edit" or
    "extend" it *requires* `ratio: 'adaptive'` and (for edit) `duration: -1`, and fails
    asynchronously otherwise. We pin `omni_reference_task_type: 'reference'` whenever a
    `reference_*` asset is attached so the user's ratio/duration are honoured
  - 2.5 supports 480p/720p/1080p but **not 4K**; 2.0 does 4K
- Frontend sends `res = '480p'`; ratio/duration/audio come from the settings panel
- T2V/I2V/V2V chosen by what's attached: text-only / + reference image / + reference video
- BytePlus response shape: `d.content.video_url` (string, not array) — unwrapped server side now
- **No upscaling.** The finished video is stored to R2 and dropped straight into the
  library. The Fal Topaz pass that used to run in the background is gone, along with
  `/api/upscale`, `/api/upscale/status`, `falRequest()` and the "Upscaling…" card badge.
  Old library rows may still carry `upscaling` / `upscaleRequestId` / `res: 'Upscaled'`
  — dead fields now, ignored by the renderer, no migration needed
- **One key for both models** — `BYTEPLUS_API_KEY`. 2.0 and 2.5 bill to the same account,
  so polling needs only the task id; don't reintroduce per-model key plumbing
- **Output is hardcoded to 480p** for both models (`res = '480p'` in `doGenerate`). 2.5 can
  do 720p / 1080p (10-bit) and 2.0 can do 4K, but no resolution picker is exposed yet —
  `VID_MODELS[*].rates` and `VID_MODEL_INFO` already carry the per-tier prices for one

### Vivix W1.2 — the ONLY model on the Video page (since 2026-12-10)
The owner asked to remove Seedance from the Video page and match the Vivix playground
(https://platform.vivix.ai/video-gen/w1) option for option. Seedance code stays server
side only (old jobs still poll; the Ads pipeline calls BytePlus directly).
- API: `https://api.vivix.ai`, `Authorization: Bearer $VIVIX_API_KEY`. Docs:
  https://docs.vivix.ai/video-generation/w-video-generation. Every answer is an envelope
  `{ code, message, data }`; `code: 0` is success.
- **Options on the page = the Vivix playground:**
  - Speed → model id: Ultra Fast `vivix-w1.2-ultrafast` (default, as on Vivix), Fast
    `vivix-w1.2-fast`, Auto `vivix-w1.2-auto`, Normal `vivix-w1.2`. `GET /v1/models` lists
    only some of these, but all four are accepted by our key (checked 2026-12-10).
  - Aspect ratio 16:9 / 9:16 / 4:3 / 3:4 / 1:1 (no 21:9). Duration 5–15 s (the API's own
    error text says 5–30, the playground and docs say 15).
  - Resolution 720p / 1080p / 2K (`1440p`). Prompt enhancement Standard / Enhanced (`pe_mode`).
  - References: up to 8 images, 4 audio clips, 4 videos (audio and video ≤15 s each, ≤20 s
    per kind in total). Or first / last frame — **frames can't be combined with references**
    (Vivix 20004), checked on the page and in `vivixSubmit`.
  - No audio switch: output always has sound.
- **Uploads:** the page posts each file as raw bytes to `POST /api/vivix-upload?kind=images|audios|videos`
  as soon as it's picked; the server forwards to Vivix `/v1/files/<kind>` and returns Vivix's
  URL. Generate then sends only URLs. **Vercel refuses request bodies over ~4.5 MB**
  (measured: 4 MB ok, 6 MB → 413), so the page caps files at 4 MB and shrinks images to
  ≤2048 px JPEG. Bigger videos: paste a link (or library "Use as Ref") — the server
  downloads links and re-uploads them at submit time (no size cap on that path besides
  Vivix's 20 MB).
- Vivix sniffs uploads and rejects a declared type that doesn't match (20008). Accepted
  (tested): image/jpeg|png|webp, audio/mpeg|wav|mp4|ogg|webm (**not** audio/x-wav),
  video/mp4|quicktime|webm. `sniffMime()` decides the type from the bytes.
- `/api/generate-video` with `model: 'vivix-w1-2'` takes `{ prompt, speed, resolution, peMode,
  ratio, duration, refImages[], refAudios[], refVideos[], firstFrame, lastFrame }`. Job ids
  come back as `vx_<job_id>`, which is how `/api/video-task` knows to poll Vivix. The page
  polls Vivix jobs every 10 s for 5 minutes, then every 30 s.
- **Pricing** (docs, listed as limited-time rates), USD per output second:

  | Speed | 720p | 1080p | 2K |
  |---|---|---|---|
  | Normal | 0.005 | 0.010 | 0.015 |
  | Auto | 0.009 | 0.019 | 0.0285 |
  | Fast | 0.016 | 0.030 | 0.045 |
  | Ultra Fast | 0.028 | 0.040 | 0.060 |

  Plus: reference images $0.015 per request for 1–5 (+$0.015 each after); audio $0.003 per
  5 s (all clips together, rounded up); reference video $0.06 / $0.09 / $0.12 per second
  (by output resolution). Frames are free. Customer pays ×1.3, rounded to 0.1 credit
  ($0.033) — e.g. 10 s 720p: Normal $0.07, Ultra Fast $0.36. `VX` in the page holds these.
- Real test 2026-12-10 (Normal, 5 s, 9:16): queued → processing → succeeded in ~42 s;
  720×1264 MP4 with sound, served from `clipgen-us.vivix.ai`.
- Error codes: 10003 bad key, 10005 Vivix balance empty, 10010 speed not enabled,
  10008/30006/30008 busy (retried 3×), 30001/30009 moderation, 20004 bad parameter
  (incl. "source image is inaccessible"), 20008 upload type mismatch.

### Video pricing (BytePlus list price, USD per million tokens)
Tokens ≈ `(input video duration + output duration) × W × H × fps / 1024`.
Charged price = list × 1.3 markup, rounded to 0.1 credit ($0.033).

| Model | 480p/720p no video in | with video in | 1080p no video in | with video in |
|---|---|---|---|---|
| `dreamina-seedance-2-0-260128` | $7.00 | $4.30 | $7.70 | $4.70 |
| `dreamina-seedance-2-5-260628` | $10.70 | $6.40 | $11.70 | $7.00 |

2.0 also does 4K at $4.00 / $2.40. **2.5 is roughly 1.5× the price of 2.0.**

### Activating Seedance 2.5
2.5 is generally available, but the account must meet one of these or calls fail:
BytePlus balance > $30, an AI Savings Plan at the $30 tier or above, or a Seedance 2.5
resource pack with quota. BytePlus's error message is passed straight through to the toast.

## Frontend key details
- Settings use JS button groups (`onBtnGroup`/`getBtnGroupValue`) — no `<select>` elements
- Mobile mode: auto-detected, toggle in nav (📱/🖥️), saved to localStorage
- Video payloads are built **server side** (`/api/generate-video`); the old frontend
  `buildPayload()` helper is gone. `vidModelTag()` / `vidModelInfo()` read the picker,
  `VID_MODEL_INFO` mirrors the server's limits and rates for the cost display only
- Toast: `toast(msg, type='ok', duration=5000)` — types: `ok`, `err`, `warn`
- `safeJson(r)` — wraps `r.json()` so empty / non-JSON server responses produce a useful error string
- `saveLib()` is serialized + coalesced: only one POST `/library` in flight; concurrent saves collapse into one trailing POST (prevented ads-pipeline items vanishing after refresh)

## Known BytePlus limitations
- Real people in images rejected by content policy
- `file://` scheme rejected for `video_url` (must be public HTTPS URL)
- `draft` parameter not supported on Seedance 2.0
- `OutputAudioSensitiveContentDetected` is non-deterministic — frontend refunds and tells user to retry

## Image handling
Reference images and videos are uploaded as-is — no classifier-bypass disruption. `fileToDataUrl` (manual T2V/I2V) reads the raw file, optionally letterboxing to a target aspect ratio. `urlToDataUrl` (ads pipeline) letterboxes to `9:16`. Videos uploaded for V2V (`uploadVidFile`) go straight to the temp host.

## Ads pipeline (3-stage: idea → product ref → video)
User uploads product photos + optional description → `createAd()` POSTs to `/api/gen/ad-run` → server runs `runAdPipeline(jobId)` async, frontend polls `/api/gen/ad-job?id=…`.

**Stage order (all inside `runAdPipeline`):**
1. **Idea** — product images + description → Claude (`organic-tiktok-ad-generator` skill) → single paragraph 15-second TikTok-style ad pitch with embedded `(0–2s)`, `(2–6s)`, `(6–11s)`, `(11–15s)` beats. Cost $0.15. `extractIdeaParagraph()` strips the `**THE IDEA**` header so the paragraph can be fed straight to BytePlus.
2. **Product reference image** — user's uploaded product photos → `adGenProductRef()` → OpenAI `gpt-image-2` at `quality: 'low'`, `size: 1024x1024` → product reference sheet image (1 image). Cost $0.02. Stored to R2 if configured, hidden lib item kept for reference.
3. **Video** — `adSubmitVideo(ideaParagraph, productRefUrl, '')` → BytePlus Seedance 2.0 task, 15s, 9:16, 480p. Product ref URL attached as `role: 'reference_image'` (not first-frame). Video cost computed from pixel volume.

**Frontend ↔ server stages** (both must agree): `idea` → `productRef` → `video` → `done`. `adProgUpdateFromJob` maps these to chip IDs `idea`, `productRef`, `video`.

**Single 15s output, 9:16.** Final video saved to `lib` with `folder: adTitle` (title derived from description or the first sentence of the idea paragraph), then the job is done — no upscale step.

**`claudeApiCall(apiKey, system, messages)` helper** — uses `ANTHROPIC_API_KEY` env var, model `claude-sonnet-4-6`, 240s timeout.

**Endpoints (only two now):**
- `POST /api/gen/ad-run` — kicks off the pipeline, returns `{ jobId }`. `readBody` called FIRST (before auth) to avoid "Failed to fetch" on large image uploads.
- `GET  /api/gen/ad-job?id=<jobId>` — polled by frontend, returns full job state (stage, stageLabel, progress 0..1, adTitle, videoUrl, error).

**⚠️ Ad-blocker naming rule — NEVER use `/ads/` in any API endpoint path.**
Browser ad blockers (uBlock Origin, EasyList, AdGuard, etc.) match URL paths containing `/ads/`, `/ad-`, `ads.` etc. and silently kill the fetch before it leaves the browser. Symptoms: instant "Failed to fetch", server logs show nothing at all. Renamed to `/api/gen/{ad-run,ad-job}` to dodge this. Use neutral words (`gen`, `run`, `job`) for any new endpoint touching ads/campaigns/promotions.

**Skill file** is plain `.md` (YAML frontmatter stripped at load): `skills/organic-tiktok-ad-generator.md` → `SKILL_IDEA` constant. Read at boot via `fs.readFileSync` — server fails to start if missing.

**Frontend (Ads page):**
- `adImages[]` — `{file, dataUrl}` for uploaded product photos
- `addAdImages` / `removeAdImage` / `renderAdImages` — multi-image upload grid with × buttons
- `createAd()` — resizes images via `resizeForClaude`, POSTs to `/api/gen/ad-run`, stores `jobId` in `localStorage.ad_bg_job`, then `watchAdJob(jobId)` polls until done/failed
- `adProg*` family — animated progress bar + chips, driven by `adProgUpdateFromJob(job)` from each poll response

## Library
- `lib` items: `{ id, prompt, url, ratio, model, ts, done, type?, folder?, label? }`
- `folder` field set by ads pipeline → `renderLib()` groups by folder, then ungrouped items below
- `libFolderState[name]` tracks collapsed state per folder
- `makeLibCard(item, i)` is the per-card renderer

## Workflow
- After every code change: `git add <files> && git commit && git push origin main`
- Vercel auto-deploys on push — no manual deploy step needed
- Always deploy automatically after finishing a change, without waiting for the user to ask
