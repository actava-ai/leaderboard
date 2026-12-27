# HG-Market-System | CHI-Bench WIP partial evidence

**Coverage 23/75 overall (22/25 Provider, 1/25 UM); 10 PASS, 13 FAIL; overall pass@1 = 0.434783, mean fractional = 0.786054.** WIP checkpoint, not a full benchmark score or ranking claim. Please keep unmerged pending expansion or maintainer guidance.

## Included valid live trials (23 × exact 4-file contract)
| Domain | Task | Launch | Server image | Binary | Fractional | Checks | Judge |
| --- | --- | --- | --- | ---: | ---: | ---: | --- |
| `pa_provider` | `pa_t034_t034_o002_p01_new_referral_provider` | `003` | `926a8838…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_provider` | `pa_t011_t011_o003_p01_new_referral_provider` | `005` | `435e8d29…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_provider` | `pa_t015_t015_o002_p01_new_referral_provider` | `006` | `435e8d29…` | `0.0` | `0.0833` | `1/12` | No (USD 0) |
| `pa_provider` | `pa_t016_t016_o001_p01_new_referral_provider` | `007` | `435e8d29…` | `0.0` | `0.0909` | `1/11` | No (USD 0) |
| `pa_provider` | `pa_t012_t012_o001_p01_new_referral_provider` | `008` | `557e189c…` | `0.0` | `0.9000` | `9/10` | Yes (1 Opus 4.7, 39.12s, USD 0.70 reconciled) |
| `pa_provider` | `pa_t021_t021_o003_p01_new_referral_provider` | `010` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_provider` | `pa_t024_t024_o001_p01_new_referral_provider` | `011` | `12fcdbcc…` | `0.0` | `0.0909` | `1/11` | No (USD 0) |
| `pa_provider` | `pa_t026_t026_o003_p01_new_referral_provider` | `012` | `12fcdbcc…` | `0.0` | `0.7500` | `9/12` | No (USD 0) |
| `pa_provider` | `pa_t027_t027_o002_p01_new_referral_provider` | `013` | `12fcdbcc…` | `0.0` | `0.0909` | `1/11` | No (USD 0) |
| `pa_provider` | `pa_t028_t028_o001_p01_new_referral_provider` | `014` | `12fcdbcc…` | `0.0` | `0.7273` | `8/11` | No (USD 0) |
| `pa_provider` | `pa_t029_t029_o001_p01_new_referral_provider` | `015` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_provider` | `pa_t030_t030_o002_p01_new_referral_provider` | `016` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_provider` | `pa_t031_t031_o001_p01_new_referral_provider` | `017` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_provider` | `pa_t032_t032_o002_p01_new_referral_provider` | `018` | `12fcdbcc…` | `0.0` | `0.9167` | `11/12` | No (USD 0) |
| `pa_provider` | `pa_t033_t033_o001_p01_new_referral_provider` | `019` | `12fcdbcc…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_provider` | `pa_t035_t035_o001_p01_new_referral_provider` | `020` | `12fcdbcc…` | `1.0` | `1.0000` | `12/12` | No (USD 0) |
| `pa_provider` | `pa_t036_t036_o002_p01_new_referral_provider` | `021` | `12fcdbcc…` | `1.0` | `1.0000` | `12/12` | No (USD 0) |
| `pa_provider` | `pa_t013_t013_o002_p01_new_referral_provider` | `022` | `04e169c1…` | `0.0` | `0.9231` | `12/13` | Yes (1 Opus 4.7, 62.55s, batch4 reconciled total USD 2.43 w/ 026) |
| `pa_provider` | `pa_t014_t014_o001_p01_new_referral_provider` | `023` | `04e169c1…` | `0.0` | `0.9000` | `9/10` | Yes (1 Opus 4.7, 42.98s, batch4 reconciled total USD 2.43 w/ 026) |
| `pa_provider` | `pa_t017_t017_o001_p01_new_referral_provider` | `024` | `04e169c1…` | `0.0` | `0.8667` | `13/15` | Yes (1 Opus 4.7, 87.63s, batch4 reconciled total USD 2.43 w/ 026) |
| `pa_provider` | `pa_t018_t018_o001_p01_new_referral_provider` | `025` | `04e169c1…` | `0.0` | `0.8824` | `15/17` | Yes (1 Opus 4.7, 192.57s, batch4 reconciled total USD 2.43 w/ 026) |
| `pa_provider` | `pa_t023_t023_o003_p01_new_referral_provider` | `028` | `04e169c1…` | `0.0` | `0.8571` | `12/14` | Yes (1 Opus 4.7, 93.29s, USD null — pending console) |
| `pa_um` | `pa_t008_t008_o002_p01_mdreview_payer` | `UM-001` | `522587dd…` | `1.0` | `1.0000` | `13/13` | Yes (1 Opus 4.7, 50.77s, USD null — pending console) |

## Excluded private runs (not in `trials/`)
- `pa_t008_live_20261226_009` (`pa_provider` `pa_t008`): offline deterministic re-score valid FAIL (`0.0`, `1/11`, `0` judge calls).
- `pa_t019_live_20261226_026` (`pa_provider` `pa_t019`): ChatGPT OAuth usage limit (`invalid_oauth_quota_limit`, `1` judge call included in batch4 `$2.43`).
- `pa_t022_live_20261226_027` (`pa_provider` `pa_t022`): healthy runtime/MCP, agent created no case (`cases=0`, `0` judge calls / USD 0.00; judge-eligible so not deterministically rescorable offline).
- `um_t011_live_20261227_002` (`pa_um` `pa_t011`): healthy MCP session, `AddTestsDirError` / `HTTP 400 Bad Request` on `/export` in `begin_verification()` (`0` judge calls / USD 0.00; batch halted fail-closed, `um_t012_live_20261227_003` unlaunched).

## Cost & privacy
- **Agent (`hg-closure-codex`, `openai/gpt-6.1-sol` HIGH):** included ChatGPT OAuth, **USD 0.00 API billed** (Harbor list-price equiv across 23 valid trials: USD 8.877761, not billed).
- **Judge (`claude-opus-4-7`):** prior reconciled billing **USD 3.13** (`008`: `$0.70`, `022..026` 5 calls: `$2.43`; Haiku validation `$0.01`); **`028` (`pa_provider` `pa_t023`)** and **`UM-001` (`pa_um` `pa_t008`)** invoked once each (billed USD **null**, pending Anthropic console reconciliation).
- Portable relative paths only in `result.json`; `validity.json` and raw verifier contexts retained privately.
