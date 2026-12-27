# HG-Market-System | CHI-Bench WIP partial evidence

**Coverage 5/75 overall; Provider 5/25 (2 PASS, 3 FAIL; pass@1 = 0.40, mean fractional = 0.614848).** This is a WIP checkpoint, not a full benchmark score or ranking claim. Please do not merge/rank until the packet is expanded or maintainers confirm partial handling.

## Included valid live trials (exact 4-file contract each)
| Task | Launch | Server image | Binary | Fractional | Checks | Judge |
| --- | --- | --- | ---: | ---: | ---: | --- |
| `pa_t034_t034_o002_p01_new_referral_provider` | `003` | `926a8838…` | `1.0` | `1.0000` | `11/11` | No (`USD 0`) |
| `pa_t011_t011_o003_p01_new_referral_provider` | `005` | `435e8d29…` | `1.0` | `1.0000` | `11/11` | No (`USD 0`) |
| `pa_t015_t015_o002_p01_new_referral_provider` | `006` | `435e8d29…` | `0.0` | `0.0833` | `1/12` | No (`USD 0`) |
| `pa_t016_t016_o001_p01_new_referral_provider` | `007` | `435e8d29…` | `0.0` | `0.0909` | `1/11` | No (`USD 0`) |
| `pa_t012_t012_o001_p01_new_referral_provider` | `008` | `557e189c…` | `0.0` | `0.9000` | `9/10` | Yes (`1` call `claude-opus-4-7`, `39.12s`) |

## Excluded private offline re-score (pending maintainer protocol confirmation)
- `pa_t008_live_20261226_009` (`pa_t008_t008_o002_p01_new_referral_provider`): agent completed cleanly and saved exact snapshot `7d49d3f8…`, but the pre-fix wrapper guard aborted before scoring because `cases=0`. Re-scoring that exact read-only snapshot offline with the unmodified official deterministic verifier produced **valid FAIL (`0.0`, `1/11`, `0` judge calls)**. Retained privately and **not** included in `trials/` until maintainers confirm whether offline deterministic re-scoring is accepted for leaderboard attribution.

## Cost & privacy notes
- **Agent (`hg-closure-codex`, `openai/gpt-6.1-sol` HIGH):** included ChatGPT OAuth subscription, **USD 0.00 API billed** (Harbor list-price equivalent across 5 trials: USD 1.897269, not billed).
- **Judge (`claude-opus-4-7`):** `0` calls on `003`/`005`/`006`/`007` (USD 0.00); **exact `1` call on `008`** (`39.12s`, `2` rubrics; upstream `WorkspaceJudge` does not emit billed USD/tokens, pending Anthropic console reconciliation). `mean_cost_usd` in `results.csv`/`submission.json` is `0.0` for agent API + non-judge trials and does not include that single unmetered judge call.
- Earlier infrastructure-only attempts (`001`, `002`, `004`) had no valid score and are documented in `provenance.json`.
- Only portable relative paths appear in `result.json`; `validity.json` and raw verifier contexts are retained privately.
