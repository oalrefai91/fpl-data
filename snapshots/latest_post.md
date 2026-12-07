# POST snapshot — GW14 (generated 2026-12-07T18:29:42Z, live)

## ⛔ GATE: HOLD — 7 item(s)

| # | Param | Status | What is needed |
|---|---|---|---|
| 1 | C2 | MISSING | SofaScore minutes are browser-only |
| 2 | C11 | PARTIAL | three models; FotMob and SofaScore share the Opta feed — count them as ONE provider |
| 3 | C12 | MISSING | confirm |
| 4 | C13 | PARTIAL | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; NULL = MISSING: xAG / xG chain / xG build-up empty for 7/10 matches (NEW v SUN, AVL v CRY, LEE v IPS, EVE v FUL, BRE v MCI, BOU v HUL, CHE v LIV) — re-pulled automatically by later runs (late-field refresh); PL id resolved from /v1/leagues: l_4WFCIZ |
| 5 | C13b | MISSING | confirm |
| 6 | C15 | MISSING | confirm |
| 7 | C18 | MISSING | confirm |

### Expected — accepted states, no decision needed (never ask about these)

| Param | Tag | Runner sees | Why it is expected |
|---|---|---|---|
| C3 | EXPECTED — FEEDER | MISSING | substitution reasons are derived by gen.py from SofaScore incidents (Tuesday feeder); the runner only sees FotMob events |
| C5 | EXPECTED — FEEDER | PARTIAL | starter baseline (last-3 ×3, older ×1, injured excluded, contested slots) is computed by gen.py from SofaScore lineups; not a runner item |
| C10 | EXPECTED — FEEDER | MISSING | goals prevented / saves / claims per match come from the SofaScore feeder gk rows; the runner has FPL saves only |
| C16 | EXPECTED — FEEDER | MISSING | per-match heat maps for every player come from the SofaScore feeder (Block B-ext); the runner cannot reach SofaScore |
| C19 | EXPECTED — FEEDER | MISSING | through balls, progressive carries, offsides per player come from the SofaScore feeder ext stats; the runner's FotMob part is the cross-check |

Sources: Understat clubs 0/20, FotMob matches 0/0.

## PitchAPI (C13) — creation and progression, last GW

| Player | Min | SCA | GCA | xAG | xT off | xG chain / build-up | Prog passes | Into box | Prog carries | Carries into box | Take-ons |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Trafford (LEE) | 94 | 0 | 0 | None | 0.0209 | None / None | 0 | 0 | 0 | 0 | 0/0 |
| Konsa (ARS) | 93 | 0 | 0 | 0 | 0.0299 | 0.3895 / 0.3895 | 1 | 0 | 0 | 0 | 0/0 |
| Bogle (LEE) | 94 | 2 | 0 | None | 0.0483 | None / None | 4 | 3 | 2 | 0 | 0/1 |
| De Cuyper (BHA) | 67 | 3 | 0 | 0.0314 | -0.4145 | 1.2022 / 0.514 | 2 | 1 | 0 | 0 | 0/1 |
| Tavernier (BOU) | 75 | 7 | 0 | None | -0.0654 | None / None | 2 | 3 | 1 | 0 | 3/6 |
| Manzambi (AVL) | 45 | 3 | 0 | None | -0.0906 | None / None | 0 | 0 | 3 | 0 | 1/1 |
| Rudoni (COV) | 94 | 2 | 0 | 0 | 0.1248 | 1.0917 / 1.0917 | 0 | 1 | 3 | 1 | 1/4 |
| Groß (BHA) | 93 | 5 | 0 | 0.4238 | 0.2312 | 0.7887 / 0.5477 | 5 | 2 | 0 | 0 | 0/0 |
| Isak (LIV) | 63 | 2 | 0 | None | 0.1538 | None / None | 1 | 0 | 0 | 1 | 1/2 |
| Calvert-Lewin (LEE) | 94 | 0 | 0 | None | 1.3245 | None / None | 0 | 0 | 0 | 0 | 0/2 |
| Haaland (MCI) | 96 | 1 | 0 | None | 0.3068 | None / None | 0 | 2 | 1 | 0 | 0/0 |
| Verbruggen (BHA) | 93 | 0 | 0 | 0 | 0.015 | 0.0387 / 0.0387 | 0 | 0 | 0 | 0 | 0/0 |
| Jacquet (LIV) | 95 | 0 | 0 | None | 0.0344 | None / None | 3 | 0 | 0 | 0 | 1/1 |
| Rogers (CHE) | 95 | 6 | 1 | None | 0.0384 | None / None | 5 | 4 | 4 | 1 | 2/6 |
| Van Hecke (TOT) | 93 | 0 | 0 | 0 | 0.094 | 1.0897 / 1.0897 | 5 | 0 | 0 | 0 | 0/0 |
| Calafiori (ARS) | 60 | 1 | 0 | 0.0195 | 0.0042 | 0.3779 / 0.3585 | 1 | 1 | 0 | 0 | 0/0 |
| Hill (BOU) | 96 | 3 | 0 | None | 0.0186 | None / None | 3 | 0 | 0 | 0 | 0/1 |
| Evanilson (BOU) | 96 | 5 | 0 | None | 0.0831 | None / None | 4 | 0 | 0 | 0 | 2/4 |
| Ajer (BRE) | 96 | 2 | 0 | None | 0.1546 | None / None | 9 | 3 | 1 | 0 | 1/1 |
| Palmer (CHE) | 82 | 8 | 1 | None | -0.0509 | None / None | 4 | 1 | 1 | 1 | 1/3 |
| N.Jackson (AVL) | 59 | 2 | 0 | None | -0.0538 | None / None | 0 | 0 | 0 | 0 | 0/0 |
| Mateta (CRY) | 77 | 1 | 1 | None | 1.449 | None / None | 0 | 0 | 0 | 0 | 1/2 |
| Muharemović (LEE) | 94 | 1 | 0 | None | 0.1492 | None / None | 5 | 1 | 1 | 0 | 1/1 |
| Wirtz (LIV) | 82 | 1 | 0 | None | 0.0234 | None / None | 2 | 0 | 0 | 0 | 2/2 |
| Szoboszlai (LIV) | 90 | 1 | 0 | None | -0.0834 | None / None | 2 | 1 | 0 | 0 | 1/1 |
| Cherki (MCI) | 20 | 1 | 0 | None | -0.0251 | None / None | 0 | 0 | 0 | 0 | 0/0 |
| B.Fernandes (MUN) | 94 | 15 | 2 | 1.1064 | 1.4958 | 2.0472 / 1.3539 | 9 | 8 | 4 | 2 | 1/1 |
| Cunha (MUN) | 68 | 3 | 0 | 0.0265 | 1.4879 | 1.3427 / 0.5885 | 1 | 1 | 0 | 0 | 1/3 |
| Barnes (NEW) | 93 | 9 | 0 | None | 0.1692 | None / None | 5 | 2 | 6 | 4 | 4/5 |
| Gibbs-White (NFO) | 93 | 8 | 0 | 0.3786 | 0.0189 | 0.8514 / 0.419 | 4 | 3 | 5 | 2 | 5/6 |
| Kinsky (TOT) | 93 | 0 | 0 | 0 | 0.0188 | 0.2362 / 0.2362 | 1 | 0 | 0 | 0 | 0/0 |
| Vuskovic (BHA) | 93 | 2 | 0 | 0.0293 | 0.1411 | 0.4349 / 0.4056 | 11 | 2 | 3 | 0 | 0/0 |
| Silva (BOU) | 96 | 4 | 0 | None | 0.0989 | None / None | 6 | 2 | 5 | 0 | 0/0 |
| Tzolakis (HUL) | 96 | 0 | 0 | None | 0.0228 | None / None | 0 | 0 | 0 | 0 | 0/0 |

Team (PitchAPI): CHE PPDA 7.51, field tilt 64.2, box entries 17, direct speed 2.46; LIV PPDA 8.68, field tilt 35.8, box entries 10, direct speed 2.32; AVL PPDA 8.09, field tilt 84.6, box entries 15, direct speed 1.74; CRY PPDA 15.93, field tilt 15.4, box entries 4, direct speed 2.53; LEE PPDA 8.74, field tilt 55.1, box entries 10, direct speed 2.23; IPS PPDA 13.85, field tilt 44.9, box entries 6, direct speed 2.71; BOU PPDA 6.52, field tilt 73.7, box entries 16, direct speed 1.84; HUL PPDA 11.41, field tilt 26.3, box entries 6, direct speed 3.06; MUN PPDA 9.15, field tilt 59.6, box entries 16, direct speed 2.21; COV PPDA 13.41, field tilt 40.4, box entries 9, direct speed 2.5; NFO PPDA 15.48, field tilt 40.9, box entries 8, direct speed 2.87; BHA PPDA 6.34, field tilt 59.1, box entries 12, direct speed 1.83; BRE PPDA 9.23, field tilt 49, box entries 10, direct speed 1.95; MCI PPDA 9.67, field tilt 51, box entries 9, direct speed 1.97; EVE PPDA 17.82, field tilt 62.5, box entries 13, direct speed 1.88; FUL PPDA 11.41, field tilt 37.5, box entries 14, direct speed 1.79; NEW PPDA 6.33, field tilt 77.1, box entries 16, direct speed 2.22; SUN PPDA 13.96, field tilt 22.9, box entries 7, direct speed 4.53; TOT PPDA 13.93, field tilt 39.7, box entries 6, direct speed 2.09; ARS PPDA 6.56, field tilt 60.3, box entries 17, direct speed 1.48

## Tracked players — per-match facts (owned first, then pool)

| Player | Opp | Min FPL/US/FM | Pts | G/A | xG FPL / US / Opta | xA US / Opta | Shots (SoT) | KP | DefCon (CBI+R+T) | BPS/Bonus | Sub | Ref |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Konsa (ARS) | @ TOT | 90/—/— | 3 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 10 (7+7+3) | 15/0 | 90 | — |
| Bogle (LEE) | v IPS | 90/—/— | 2 | 0/0 | 0.02 / — / — | — / — | — (—) | — | 7 (3+14+4) | 13/0 | 90 | — |
| De Cuyper (BHA) | @ NFO | 67/—/— | 6 | 0/0 | 0.62 / — / — | — / — | — (—) | — | 2 (1+5+1) | 14/0 | 67' | — |
| Jacquet (LIV) | @ CHE | 90/—/— | 1 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 7 (5+3+2) | 4/0 | 90 | — |
| Van Hecke (TOT) | v ARS | 90/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 8 (8+1+0) | 10/0 | 90 | — |
| Isak (LIV) | @ CHE | 63/—/— | 2 | 0/0 | 0.02 / — / — | — / — | — (—) | — | 1 (0+1+0) | 14/0 | 63' | — |
| Calvert-Lewin (LEE) | v IPS | 90/—/— | 13 | 2/0 | 0.89 / — / — | — / — | — (—) | — | 2 (0+2+0) | 53/3 | 90 | — |
| Haaland (MCI) | @ BRE | 90/—/— | 6 | 1/0 | 0.79 / — / — | — / — | — (—) | — | 6 (2+3+1) | 19/0 | 90 | — |
| Trafford (LEE) | v IPS | 90/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+7+0) | 4/0 | 90 | — |
| Verbruggen (BHA) | @ NFO | 90/—/— | 9 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (1+7+0) | 31/3 | 90 | — |
| Tavernier (BOU) | v HUL | 75/—/— | 2 | 0/0 | 0.18 / — / — | — / — | — (—) | — | 4 (0+3+1) | 22/0 | 75' | — |
| Manzambi (AVL) | v CRY | 45/—/— | 1 | 0/0 | 0.03 / — / — | — / — | — (—) | — | 4 (0+2+2) | 8/0 | 45' | — |
| Rudoni (COV) | @ MUN | 90/—/— | 8 | 1/0 | 0.89 / — / — | — / — | — (—) | — | 4 (2+1+1) | 32/1 | 90 | — |
| Groß (BHA) | @ NFO | 90/—/— | 3 | 0/0 | 0.08 / — / — | — / — | — (—) | — | 5 (1+4+0) | 17/0 | 90 | — |
| Rogers (CHE) | v LIV | 90/—/— | 3 | 0/0 | 0.25 / — / — | — / — | — (—) | — | 3 (1+2+0) | 17/0 | 90 | — |
| Calafiori (ARS) [pool] | @ TOT | 60/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 4 (4+2+0) | 4/0 | 60' | — |
| Hill (BOU) [pool] | v HUL | 90/—/— | 1 | 0/0 | 0.04 / — / — | — / — | — (—) | — | 6 (5+2+1) | -2/0 | 90 | — |
| Ajer (BRE) [pool] | v MCI | 90/—/— | 2 | 0/0 | 0.13 / — / — | — / — | — (—) | — | 6 (6+3+0) | 13/0 | 90 | — |
| Muharemović (LEE) [pool] | v IPS | 90/—/— | 4 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 12 (9+4+3) | 17/0 | 90 | — |
| Vuskovic (BHA) [pool] | @ NFO | 90/—/— | 9 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 8 (7+8+1) | 31/3 | 90 | — |
| Silva (BOU) [pool] | v HUL | 90/—/— | 1 | 0/0 | 0.34 / — / — | — / — | — (—) | — | 5 (2+4+3) | 8/0 | 90 | — |
| Evanilson (BOU) [pool] | v HUL | 90/—/— | 2 | 0/0 | 0.24 / — / — | — / — | — (—) | — | 3 (1+2+0) | 10/0 | 90 | — |
| N.Jackson (AVL) [pool] | v CRY | 59/—/— | 1 | 0/0 | 0.17 / — / — | — / — | — (—) | — | 0 (0+0+0) | 1/0 | 59' | — |
| Mateta (CRY) [pool] | @ AVL | 77/—/— | 13 | 2/0 | 0.52 / — / — | — / — | — (—) | — | 2 (1+1+0) | 58/3 | 77' | — |
| McBurnie (HUL) [pool] | @ BOU | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Wissa (NEW) [pool] | v SUN | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Kinsky (TOT) [pool] | v ARS | 90/—/— | 3 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (1+7+0) | 13/0 | 90 | — |
| Tzolakis (HUL) [pool] | @ BOU | 90/—/— | 11 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (2+11+0) | 45/3 | 90 | — |
| Palmer (CHE) [pool] | v LIV | 82/—/— | 5 | 0/1 | 0.52 / — / — | — / — | — (—) | — | 5 (1+3+1) | 20/0 | 82' | — |
| Wirtz (LIV) [pool] | @ CHE | 82/—/— | 2 | 0/0 | 0.10 / — / — | — / — | — (—) | — | 8 (2+1+5) | 9/0 | 82' | — |
| Szoboszlai (LIV) [pool] | @ CHE | 90/—/— | 2 | 0/0 | 0.30 / — / — | — / — | — (—) | — | 5 (1+1+3) | 14/0 | 90 | — |
| Cherki (MCI) [pool] | @ BRE | 13/—/— | 1 | 0/0 | 0.07 / — / — | — / — | — (—) | — | 2 (0+2+0) | 2/0 | 13' | — |
| B.Fernandes (MUN) [pool] | v COV | 90/—/— | 16 | 1/2 | 0.32 / — / — | — / — | — (—) | — | 10 (3+6+1) | 63/3 | 90 | — |
| Cunha (MUN) [pool] | v COV | 68/—/— | 14 | 2/0 | 0.72 / — / — | — / — | — (—) | — | 3 (0+3+0) | 53/2 | 68' | — |
| Barnes (NEW) [pool] | v SUN | 90/—/— | 2 | 0/0 | 0.18 / — / — | — / — | — (—) | — | 3 (0+3+0) | 24/0 | 90 | — |
| Gibbs-White (NFO) [pool] | v BHA | 90/—/— | 3 | 0/0 | 0.54 / — / — | — / — | — (—) | — | 6 (0+3+3) | 19/0 | 90 | — |

## Consistency flags

- Minutes disagree: none
- xG models differ by >0.25: none
- FPL points vs FotMob fantasy points: all equal

## Team level

- CHE: Understat xG None goals None (A v None); FotMob ref None; 
- LIV: Understat xG None goals None (A v None); FotMob ref None; 
- AVL: Understat xG None goals None (A v None); FotMob ref None; 
- CRY: Understat xG None goals None (A v None); FotMob ref None; 
- LEE: Understat xG None goals None (A v None); FotMob ref None; 
- IPS: Understat xG None goals None (A v None); FotMob ref None; 
- BOU: Understat xG None goals None (A v None); FotMob ref None; 
- HUL: Understat xG None goals None (A v None); FotMob ref None; 
- MUN: Understat xG None goals None (A v None); FotMob ref None; 
- COV: Understat xG None goals None (A v None); FotMob ref None; 
- NFO: Understat xG None goals None (A v None); FotMob ref None; 
- BHA: Understat xG None goals None (A v None); FotMob ref None; 
- BRE: Understat xG None goals None (A v None); FotMob ref None; 
- MCI: Understat xG None goals None (A v None); FotMob ref None; 
- EVE: Understat xG None goals None (A v None); FotMob ref None; 
- FUL: Understat xG None goals None (A v None); FotMob ref None; 
- NEW: Understat xG None goals None (A v None); FotMob ref None; 
- SUN: Understat xG None goals None (A v None); FotMob ref None; 
- TOT: Understat xG None goals None (A v None); FotMob ref None; 
- ARS: Understat xG None goals None (A v None); FotMob ref None; 

## Coverage C1–C19

| # | Status | Source | Note |
|---|---|---|---|
| C1 | OK | event/N/live minutes | official FPL minutes |
| C2 | MISSING | Understat (0/34) + FotMob/Opta (0/34) | SofaScore minutes are browser-only |
| C3 | MISSING | FotMob events (sub minute, injuredPlayerOut flag) | the REASON (tactical/game state) is a MID-cadence report item |
| C4 | OK | live minutes/starts + bootstrap status/news | why-absent text = FPL news; empty news → check reports |
| C5 | PARTIAL | derived across GWs | needs a per-club regular-starter baseline — not yet computed |
| C6 | OK | event/N/live total_points |  |
| C7 | OK | event/N/live |  |
| C8 | OK | event/N/live bonus + bps | final after data_checked |
| C9 | OK | event/N/live defensive_contribution, CBI, recoveries, tackles |  |
| C10 | MISSING | FPL saves; goals prevented needs xGOT faced (FotMob/SofaScore GK stats) | GK-only |
| C11 | PARTIAL | FPL own xG/xA/xGI + Understat + FotMob(Opta) | three models; FotMob and SofaScore share the Opta feed — count them as ONE provider |
| C12 | MISSING | FotMob total/on-target shots, big chances; Understat shots |  |
| C13 | PARTIAL | PitchAPI advanced/players (34/34 matched, 10/10 matches) — SCA, GCA, xT (possession value), progressive passes/carries, carries into box, take-ons, xG chain/build-up, xAG; team PPDA/field tilt | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; NULL = MISSING: xAG / xG chain / xG build-up empty for 7/10 matches (NEW v SUN, AVL v CRY, LEE v IPS, EVE v FUL, BRE v MCI, BOU v HUL, CHE v LIV) — re-pulled automatically by later runs (late-field refresh); PL id resolved from /v1/leagues: l_4WFCIZ |
| C14 | OK | event/N/live cards |  |
| C15 | MISSING | Understat shot list (X, Y, xG, result, situation, body, last action) + FotMob shotmap (xGOT) |  |
| C16 | MISSING | SofaScore /event/{id}/player/{pid}/heatmap — browser only | not scriptable; attended POST step or device-bound task |
| C17 | OK | fixtures/?event=N (opponent, venue) | archetype comes from the team profile (F5) |
| C18 | MISSING | FotMob tackles/interceptions/clearances/blocks/aerials/recoveries |  |
| C19 | MISSING | FotMob accurate crosses, dribbles, passes into final third | through balls, progressive carries, offsides per player: SofaScore (browser) or FBref (blocked) |
