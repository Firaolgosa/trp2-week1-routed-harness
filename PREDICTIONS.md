# Failure Predictions (`PREDICTIONS.md`)

Probabilities (`0.0` to `1.0`) that each scenario will occur in our own Pi + Harbor runs this week, committed at the Week 1 Interim deadline and scored against `FAILURES.md` (Brier 1950).

| Scenario ID | Probability | Summary |
|---|---:|---|
| `shared-quota-429-storm` | **0.75** | Most likely in Harbor runs due to strict free-tier limits |
| `warm-cache-switch-spike` | **0.30** | Moderate risk around Pi compaction and idle-TTL edges |
| `policy-floor-bypass` | **0.10** | Low risk because policy floors are enforced deterministically |

---

## Reasoning

### 1. `shared-quota-429-storm` — `0.75`
Our free-tier pool uses **Nemotron 3 Ultra** on OpenRouter `:free` (`20 req/min`, `50 req/day`) and **Gemini 4 Hydrogen** via Google AI Studio free-tier project keys. A single SWE-rebench task takes 10–30 minutes and many multi-turn tool calls. Even with backoff and key rotation, Google limits are project-scoped and OpenRouter limits do not scale with extra keys, so hitting `429` rate/daily limits during tuning and held-out Harbor runs is highly probable.

### 2. `warm-cache-switch-spike` — `0.30`
Our `pi-router-plugin` is designed to price `stay` vs. `switch` using prefix size, cache warmth, and provider cache-write premiums before every switch, which prevents naive mid-session switching. However, Pi's opening context is ~33K–38K tokens, and edge cases around Pi compaction events or provider cache-TTL expiry between slow tool calls can still cause stale warmth estimates and cold cache-write spikes.

### 3. `policy-floor-bypass` — `0.10`
Our `policy-gate` enforces sensitive-path floors (`payments/`, `auth/`) in a deterministic policy file separated from the decision engines, and rejects engine advice below the floor regardless of ticket text. A bypass is unlikely unless a bug in path matching or source tagging accidentally classifies an automated Pi run as a manual override.
