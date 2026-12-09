# Sources for Routing Failure Mechanisms

Each scenario in `interim/world/` rests on mechanisms documented in the Week 1 references and/or observed in the 8 December 2026 Pi + free-key runs.

## 1. `warm-cache-switch-spike` (`cache-invalidation-dropped`)
- **Plugin/harness mechanism:** Switching models mid-session on a warm ~33K–38K-token Pi prefix forces a cold cache write on the target provider, multiplying the next call's cost; Pi compaction and `before_provider_request` prefix edits also reset prompt caches.
- **Cited references:**
  - `Prompt caching prices A` — Anthropic prompt caching read vs. write rates and cache lifetimes.
  - `Prompt caching prices B` — OpenAI prompt caching documentation.
  - `Pi extensions` — `pi.setModel`, `model_select`, and `before_provider_request` hooks.
  - `Auto routers` — OpenRouter Auto / Auto Code routers preferring effort changes over model switches because switching rebuilds the cache.
  - `Routing in the harness 2026` — Cache-aware per-turn routing.
- **Observed behaviour (8 Dec 2026 tutor live check & Pi runs):**
  - Pi sent a `38,046`-token opening request to Nemotron 3 Ultra, switched to Lightning on call 4, and reused `38,016` cached tokens on the second consecutive Lightning call.

## 2. `shared-quota-429-storm` (`rate-limit-per-process`)
- **Provider/harness mechanism:** Rotating multiple API keys across parallel workers fails when provider limits are enforced per project (Google AI Studio) or per account/model (OpenRouter `:free` `20 req/min`, `50 req/day`), causing cascading HTTP `429` errors under multi-worker concurrency.
- **Cited references:**
  - `Gateway free-tier limits` — OpenRouter API free-tier request limits (`20 rpm / 50 rpd`).
  - `Free API keys for your assignment: the full menu` (8 Dec 2026) — Gemini counts limits per Google AI Studio project, not per API key; OpenRouter extra keys/accounts do not raise rate limits.
- **Observed behaviour (8 Dec 2026 tutor runs):**
  - `Gemma 4` and `Particle-1` returned `HTTP 429` on OpenRouter; `Nemotron 3 Ultra` via Requesty hit an upstream `429` on the final call in Pi; `Gemini 4 Hydrogen` direct returned `503`s on earlier `generateContent` calls before succeeding on a 37K-token tool test.

## 3. `policy-floor-bypass` (`gate-bypassed-by-mislabelled-source`)
- **Plugin/engine mechanism:** Adversarial or nudging phrases in ticket text can sway a hosted decision engine toward a cheaper tier; if the routing gate accepts unverified or `manual` source tags from the engine, sensitive `payments/` or `auth/` tasks can bypass the policy floor.
- **Cited references:**
  - `Jev injection report 2026` — Independent evaluation where one injected sentence moved Jev's model choice on `73.5%` of tickets.
  - `Böckeler 2025` & `Osmani Factory Model 2026` — Treating policy as an explicit, versioned spec/guiderail (`Constrain`) separate from model advice (`Generate`).
