# HG-Market-System | CHI-Bench WIP partial evidence

**Coverage 33/75 overall (22/25 Provider, 11/25 UM); 13 PASS, 20 FAIL; overall pass@1 = 0.393939, mean fractional = 0.812957.** WIP checkpoint, not a full benchmark score or ranking claim. Please keep unmerged pending expansion or maintainer guidance.

## Included valid live trials (33 × exact 4-file contract)
| Domain | Task | Launch | Server image | Binary | Fractional | Checks | Judge |
| --- | --- | --- | --- | ---: | ---: | ---: | --- |
| `pa_provider` | `pa_t034_t034_o002_p01_new_referral_provider` | `003` | `926a8838…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_provider` | `pa_t011_t011_o003_p01_new_referral_provider` | `005` | `435e8d29…` | `1.0` | `1.0000` | `11/11` | No (USD 0) |
| `pa_provider` | `pa_t015_t015_o002_p01_new_referral_provider` | `006` | `435e8d29…` | `0.0` | `0.0833` | `1/12` | No (USD 0) |
| `pa_provider` | `pa_t016_t016_o001_p01_new_referral_provider` | `007` | `435e8d29…` | `0.0` | `0.0909` | `1/11` | No (USD 0) |
| `pa_provider` | `pa_t012_t012_o001_p01_new_referral_provider` | `008` | `557e189c…` | `0.0` | `0.9000` | `9/10` | Yes (1 Opus 4.7, 39.12s, aggregate USD 4.85 @10:59Z) |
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
| `pa_provider` | `pa_t013_t013_o002_p01_new_referral_provider` | `022` | `04e169c1…` | `0.0` | `0.9231` | `12/13` | Yes (1 Opus 4.7, 62.55s, aggregate USD 4.85 @10:59Z) |
| `pa_provider` | `pa_t014_t014_o001_p01_new_referral_provider` | `023` | `04e169c1…` | `0.0` | `0.9000` | `9/10` | Yes (1 Opus 4.7, 42.98s, aggregate USD 4.85 @10:59Z) |
| `pa_provider` | `pa_t017_t017_o001_p01_new_referral_provider` | `024` | `04e169c1…` | `0.0` | `0.8667` | `13/15` | Yes (1 Opus 4.7, 87.63s, aggregate USD 4.85 @10:59Z) |
| `pa_provider` | `pa_t018_t018_o001_p01_new_referral_provider` | `025` | `04e169c1…` | `0.0` | `0.8824` | `15/17` | Yes (1 Opus 4.7, 192.57s, aggregate USD 4.85 @10:59Z) |
| `pa_provider` | `pa_t023_t023_o003_p01_new_referral_provider` | `028` | `04e169c1…` | `0.0` | `0.8571` | `12/14` | Yes (1 Opus 4.7, 93.29s, aggregate USD 4.85 @10:59Z) |
| `pa_um` | `pa_t008_t008_o002_p01_mdreview_payer` | `UM-001` | `522587dd…` | `1.0` | `1.0000` | `13/13` | Yes (1 Opus 4.7, 50.77s, aggregate USD 4.85 @10:59Z) |
| `pa_um` | `pa_t012_t012_o001_p01_triage_payer` | `UM-003` | `522587dd…` | `1.0` | `1.0000` | `21/21` | No (USD 0) |
| `pa_um` | `pa_t013_t013_o002_p01_nurse_review_payer` | `UM-004` | `99bc0cb7…` | `1.0` | `1.0000` | `31/31` | Yes (1 Opus 4.7, 84.16s, USD null — pending console) |
| `pa_um` | `pa_t017_t017_o001_p01_mdreview_payer` | `UM-005` | `99bc0cb7…` | `0.0` | `0.9600` | `24/25` | Yes (1 Opus 4.7, 70.16s, USD null — pending console) |
| `pa_um` | `pa_t018_t018_o001_p01_mdreview_payer` | `UM-006` | `99bc0cb7…` | `1.0` | `1.0000` | `36/36` | Yes (1 Opus 4.7, 120.89s, USD null — pending console) |
| `pa_um` | `pa_t021_t021_o003_p01_mdreview_payer` | `UM-007` | `acdbf0a1…` | `0.0` | `0.6591` | `29/44` | Yes (1 Opus 4.7, 172.74s, USD null — pending console) |
| `pa_um` | `pa_t022_t022_o001_p01_nurse_review_payer` | `UM-008` | `acdbf0a1…` | `0.0` | `0.6591` | `29/44` | Yes (1 Opus 4.7, 213.91s, USD null — pending console) |
| `pa_um` | `pa_t023_t023_o003_p01_triage_payer` | `UM-009` | `acdbf0a1…` | `0.0` | `0.9688` | `31/32` | Yes (1 Opus 4.7, 38.48s, USD null — pending console) |
| `pa_um` | `pa_t024_t024_o001_p01_nurse_review_payer` | `UM-010` | `3210f549…` | `0.0` | `0.9130` | `21/23` | Yes (1 Opus 4.7, 111.06s, USD null — pending console) |
| `pa_um` | `pa_t027_t027_o002_p01_nurse_review_payer` | `UM-011` | `3210f549…` | `0.0` | `0.9730` | `36/37` | Yes (1 Opus 4.7, 149.68s, USD null — pending console) |
| `pa_um` | `pa_t028_t028_o001_p01_nurse_review_payer` | `UM-012` | `3210f549…` | `0.0` | `0.6154` | `16/26` | Yes (1 Opus 4.7, 127.05s, USD null — pending console) |

## Excluded private runs (not in `trials/`)
- `pa_t008_live_20261226_009` (`pa_provider` `pa_t008`): offline deterministic re-score valid FAIL (`0.0`, `1/11`, `0` judge calls).
- `pa_t019_live_20261226_026` (`pa_provider` `pa_t019`): ChatGPT OAuth usage limit (`invalid_oauth_quota_limit`, `1` judge call).
- `pa_t022_live_20261226_027` (`pa_provider` `pa_t022`): healthy runtime/MCP, agent created no case (`cases=0`, `0` judge calls / USD 0.00).
- `um_t011_live_20261227_002` (`pa_um` `pa_t011`): healthy MCP session, upstream `save_auth_header` explicit `None` bug (`member_eligibility_verified`) caused HTTP 400 on `/export` (`0` judge calls / USD 0.00).

## Cost & privacy
- **Agent (`hg-closure-codex`, `openai/gpt-6.1-sol` HIGH):** included ChatGPT OAuth, **USD 0.00 API billed** (Harbor list-price equiv across 33 valid trials: USD 13.039593, not billed).
- **Judge (`claude-opus-4-7`):** console aggregate **USD 4.85** as of 10:59 UTC (pre-UM-Batch2); balance **USD 0.39** post-UM-Batch3, credited by one-time **USD 10.00** top-up to **USD 10.39** pre-UM-Batch4 (auto-recharge OFF); **`UM-004..012`** pending detail in console; **`UM-003` invoked 0 judge calls / USD 0.00**.
- Portable relative paths only in `result.json`; `validity.json` and raw verifier contexts retained privately.
