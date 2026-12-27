# HG-Market-System | CHI-Bench WIP partial evidence

**Coverage 21/75 overall; Provider 21/25 (9 PASS, 12 FAIL; pass@1 = 0.428571, mean fractional = 0.772481).** WIP checkpoint, not a full benchmark score or ranking claim. Please keep unmerged pending expansion or maintainer guidance.

## Included valid live trials (21 × exact 4-file contract)
| Task | Launch | Server image | Binary | Fractional | Checks | Judge |
| --- | --- | --- | ---: | ---: | ---: | --- |
| `pa_t034_t034_o002_p01_new_referral_provider` | `003` | `926a8838…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_t011_t011_o003_p01_new_referral_provider` | `005` | `435e8d29…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_t015_t015_o002_p01_new_referral_provider` | `006` | `435e8d29…` | `0.0` | `0.0833` | `1/12` | No (USD 0) |
| `pa_t016_t016_o001_p01_new_referral_provider` | `007` | `435e8d29…` | `0.0` | `0.0909` | `1/11` | No (USD 0) |
| `pa_t012_t012_o001_p01_new_referral_provider` | `008` | `557e189c…` | `0.0` | `0.9000` | `9/10` | Yes (1 Opus 4.7, 39.12s, USD 0.70 reconciled) |
| `pa_t021_t021_o003_p01_new_referral_provider` | `010` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_t024_t024_o001_p01_new_referral_provider` | `011` | `12fcdbcc…` | `0.0` | `0.0909` | `1/11` | No (USD 0) |
| `pa_t026_t026_o003_p01_new_referral_provider` | `012` | `12fcdbcc…` | `0.0` | `0.7500` | `9/12` | No (USD 0) |
| `pa_t027_t027_o002_p01_new_referral_provider` | `013` | `12fcdbcc…` | `0.0` | `0.0909` | `1/11` | No (USD 0) |
| `pa_t028_t028_o001_p01_new_referral_provider` | `014` | `12fcdbcc…` | `0.0` | `0.7273` | `8/11` | No (USD 0) |
| `pa_t029_t029_o001_p01_new_referral_provider` | `015` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_t030_t030_o002_p01_new_referral_provider` | `016` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_t031_t031_o001_p01_new_referral_provider` | `017` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_t032_t032_o002_p01_new_referral_provider` | `018` | `12fcdbcc…` | `0.0` | `0.9167` | `11/12` | No (USD 0) |
| `pa_t033_t033_o001_p01_new_referral_provider` | `019` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_t035_t035_o001_p01_new_referral_provider` | `020` | `12fcdbcc…` | `1.0` | `1.0000` | `12/12` | No (USD 0) |
| `pa_t036_t036_o002_p01_new_referral_provider` | `021` | `12fcdbcc…` | `1.0` | `1.0000` | `12/12` | No (USD 0) |
| `pa_t013_t013_o002_p01_new_referral_provider` | `022` | `04e169c1…` | `0.0` | `0.9231` | `12/13` | Yes (1 Opus 4.7, 62.55s, USD null — pending console) |
| `pa_t014_t014_o001_p01_new_referral_provider` | `023` | `04e169c1…` | `0.0` | `0.9000` | `9/10` | Yes (1 Opus 4.7, 42.98s, USD null — pending console) |
| `pa_t017_t017_o001_p01_new_referral_provider` | `024` | `04e169c1…` | `0.0` | `0.8667` | `13/15` | Yes (1 Opus 4.7, 87.63s, USD null — pending console) |
| `pa_t018_t018_o001_p01_new_referral_provider` | `025` | `04e169c1…` | `0.0` | `0.8824` | `15/17` | Yes (1 Opus 4.7, 192.57s, USD null — pending console) |

## Excluded private runs (not in `trials/`)
- `pa_t008_live_20261226_009` (`pa_t008_t008_o002_p01_new_referral_provider`): agent completed and saved snapshot `7d49d3f8…`; pre-fix guard aborted on `cases=0`. Unmodified official offline deterministic verifier scored **valid FAIL (`0.0`, `1/11`, `0` judge calls)**. Excluded pending maintainer protocol confirmation.
- `pa_t019_live_20261226_026` (`pa_t019_t019_o001_p01_new_referral_provider`): halted on ChatGPT OAuth usage limit (`NonZeroAgentExitCodeError`, `invalid_oauth_quota_limit`, reset hint `6:28 AM ART`, no retry). Judge invoked once (`63.84s`, `billed USD null`, pending Anthropic console reconciliation). Excluded from `trials/`.

## Remaining unlaunched Batch 4 tasks
- `pa_t022_live_20261226_027` (`pa_t022_t022_o001_p01_new_referral_provider`)
- `pa_t023_live_20261226_028` (`pa_t023_t023_o003_p01_new_referral_provider`)

## Cost & privacy
- **Agent (`hg-closure-codex`, `openai/gpt-6.1-sol` HIGH):** included ChatGPT OAuth, **USD 0.00 API billed** (Harbor list-price equiv across 21 trials: USD 8.054562, not billed).
- **Judge (`claude-opus-4-7`):** `0` calls on 16/21 published trials (USD 0.00); **1 call on `008`** (reconciled USD **0.70**; separate Haiku validation ~USD 0.01); **1 call each on `022..025`** (4 published) + **`026`** (1 excluded quota-hit) — billed USD **null**, pending Anthropic console reconciliation.
- Portable relative paths only in `result.json`; `validity.json` and raw verifier contexts retained privately.
