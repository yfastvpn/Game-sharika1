# 18-game recovery manifest

Scope: recovery-only inventory for the 18 titles requested by the owner. This file does not claim that a game is complete, owned/licensed, or production-ready.

## Source discovery result (2026-12-21)

The accessible repository `yfastvpn/Game-sharika1` currently contains one game archive: `Game-sharika1-monkey-greedy.zip`. Its archive passed ZIP integrity and JavaScript syntax checks (27 JS files) after a guarded repair. That archive is **not evidence that the separately named 18 titles below are present**.

The accessible `soverixnet-design/Game-center-soverixnet` repository is a public 12-card launcher. Its README explicitly says the eight original engines are hosted privately and are not included in that repository. It is not the 18-title source archive.

The earlier archive names `DUBLUV_18_Games_Expanded_Recovery.zip` and `DUBLUV_18_Games_Public_Recovery.zip` could not be located in the currently accessible GitHub repository trees or Library search results. No new upload is requested here.

## Requested title inventory

| # | Game ID | Source in current recovery repo | Work status |
|---:|---|---|---|
| 1 | greedy | Not located | Blocked: source/assets unavailable |
| 2 | geyzargreedy | Not located | Blocked: source/assets unavailable |
| 3 | roulette | Not located | Blocked: source/assets unavailable |
| 4 | lucky77 | Not located | Blocked: source/assets unavailable |
| 5 | teenpatti | Not located | Blocked: source/assets unavailable |
| 6 | crashrocket | Not located | Blocked: source/assets unavailable |
| 7 | kurdishwolf | Not located | Blocked: source/assets unavailable |
| 8 | arabnations | Not located | Blocked: source/assets unavailable |
| 9 | luckywheel | Not located | Blocked: source/assets unavailable |
| 10 | b45 | Not located | Blocked: source/assets unavailable |
| 11 | oceanhunter | Not located | Blocked: source/assets unavailable |
| 12 | mrmar | Not located | Blocked: source/assets unavailable |
| 13 | kurdistanbridge | Not located | Blocked: source/assets unavailable |
| 14 | egyptianqueen | Not located | Blocked: source/assets unavailable |
| 15 | blackbeard | Not located | Blocked: source/assets unavailable |
| 16 | zeustreasures | Not located | Blocked: source/assets unavailable |
| 17 | gateszagros | Not located | Blocked: source/assets unavailable |
| 18 | kawayasngar | Not located | Blocked: source/assets unavailable |

## Non-negotiable integration checks

For every title, before enabling it in Sharika:
- preserve a per-game user profile / stable player identity;
- route all balance changes through authenticated server APIs, with idempotent transaction IDs and audit history;
- keep Demo Coin isolated from Production Coin; never debit or credit production balances during demo testing;
- verify game sessions, round settlement, refunds, ranking/history, and admin controls;
- confirm ownership/provider authorization and license scope separately from code availability;
- verify tenant licensing and customer launch flow before offering B2B rental/licensing;
- test Android WebView responsiveness and touch input.

No production deploy, main-branch change, real-wallet transaction, or live database migration is authorized by this recovery work.


## Additional connected-repository scan

- The connected Primary GitHub account also has `soverixnet-design/StreamPlay-Rebuild`. Its README and `docs/FOUR_GAME_ENGINE.md` describe a clean-room, virtual-credit-only prototype with four baseline games: Crash, European Roulette, Greedy Baby, and Fruit Machine. These are not the same as a verified 18-game source package; no evidence connects that repository's four baselines to the owner's 18 named titles. Its main branch was not modified.
- A public repository `mohsinasif765-dotcom/api-games` contains 18 game page routes, including Greedy Lion, Euro Roulette, Lucky77 variants, and Teen Patti. It is owned by a different GitHub account, and its README is a generic Next.js scaffold. Ownership, authorization, and license to reuse its code/assets are unverified. It is therefore excluded from recovery and integration; no code or assets were copied.
- Searches across both connected GitHub accounts for the exact 18-game archive names and distinctive slugs did not locate the missing archive or matching source files.

## Monkey Greedy test findings

- The initial source syntax defect was fixed in the recovery ZIP.
- The first focused settlement test failures were caused by a test double returning camelCase fields, unlike the actual D1 adapter's decoded snake_case row. A guarded test-fixture repair was added.
- The next test run exposed a real floating-point boundary issue in Crash multiplier rounding: a mathematically exact 4.95 case evaluated as 4.94. The rounding was corrected with a small epsilon guard.
- After the fixture and rounding corrections, ZIP integrity passed, all 27 JavaScript files passed syntax checks, and all 34 core engine/API tests passed. The separate broad worker-routing audit still reports that it cannot find the expected ten payout-enabled game workers in this archive; multi-game integration coverage remains incomplete.

No production deployment, main-branch modification, live wallet transaction, or production database change was made.
