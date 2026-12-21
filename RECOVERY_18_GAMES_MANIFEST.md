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
