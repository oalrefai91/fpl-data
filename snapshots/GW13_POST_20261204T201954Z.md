# POST snapshot — GW13 (generated 2026-12-04T20:19:54Z, live)

## ⛔ GATE: HOLD — 7 item(s)

| # | Param | Status | What is needed |
|---|---|---|---|
| 1 | C2 | MISSING | SofaScore minutes are browser-only |
| 2 | C11 | PARTIAL | three models; FotMob and SofaScore share the Opta feed — count them as ONE provider |
| 3 | C12 | MISSING | confirm |
| 4 | C13 | PARTIAL | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; NULL = MISSING: xAG / xG chain / xG build-up empty for 1/10 matches (HUL v NFO) — re-pulled automatically by later runs (late-field refresh); PL id resolved from /v1/leagues: l_4WFCIZ |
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
| Verbruggen (BHA) | 93 | 0 | 0 | 0 | 0.042 | 0.2644 / 0.2644 | 1 | 0 | 0 | 0 | 0/0 |
| Jacquet (LIV) | 98 | 1 | 0 | 0.0103 | 0.1487 | 2.2862 / 2.2759 | 2 | 0 | 1 | 0 | 0/0 |
| De Cuyper (BHA) | 69 | 4 | 0 | 0.5131 | 0.164 | 0.681 / 0.681 | 3 | 5 | 0 | 0 | 0/1 |
| Van Hecke (TOT) | 45 | 2 | 0 | 0.0125 | 0.026 | 0.1872 / 0.1872 | 4 | 0 | 4 | 0 | 0/0 |
| Rogers (CHE) | 97 | 8 | 0 | 0.2154 | -0.2825 | 1.3552 / 1.0756 | 8 | 5 | 2 | 2 | 3/6 |
| Tavernier (BOU) | 32 | 2 | 0 | 0.1976 | 0.1412 | 0.6165 / 0.4189 | 1 | 0 | 0 | 0 | 0/1 |
| Rudoni (COV) | 91 | 12 | 2 | 0.694 | -0.1156 | 1.5121 / 1.0104 | 4 | 2 | 4 | 0 | 3/7 |
| Manzambi (AVL) | 84 | 2 | 0 | 0 | 0.0141 | 0.5062 / 0.1512 | 1 | 0 | 1 | 1 | 0/2 |
| Haaland (MCI) | 93 | 2 | 0 | 0.0172 | 0.8577 | 0.792 / 0.1318 | 0 | 0 | 1 | 0 | 0/1 |
| Isak (LIV) | 98 | 1 | 0 | 0 | -0.3571 | 0.9919 / 0.9919 | 0 | 0 | 0 | 0 | 0/0 |
| Barry (EVE) | 81 | 1 | 1 | 0.3168 | -0.5391 | 1.8588 / 0.427 | 0 | 0 | 1 | 0 | 0/0 |
| Trafford (LEE) | 93 | 0 | 0 | 0 | 0.0143 | 0.1251 / 0.1251 | 0 | 0 | 0 | 0 | 0/0 |
| Groß (BHA) | 93 | 9 | 0 | 0.0425 | -0.312 | 1.173 / 1.1314 | 9 | 4 | 0 | 0 | 0/0 |
| Hill (BOU) | 93 | 0 | 0 | 0 | 0.1173 | 0.3668 / 0.3668 | 2 | 1 | 1 | 0 | 0/1 |
| Evanilson (BOU) | 78 | 2 | 0 | 0.1922 | -0.1073 | 0.6567 / 0.3565 | 2 | 1 | 2 | 0 | 0/2 |
| Ajer (BRE) | 94 | 0 | 0 | 0 | 0.0251 | 0.4975 / 0.4975 | 2 | 0 | 1 | 0 | 0/0 |
| Palmer (CHE) | 97 | 6 | 0 | 0.3388 | 0.3433 | 1.4142 / 1.0249 | 4 | 3 | 5 | 2 | 1/1 |
| N.Jackson (AVL) | 73 | 2 | 0 | 0.0333 | -0.1127 | 0.292 / 0.1845 | 0 | 0 | 2 | 1 | 2/3 |
| Muharemović (LEE) | 93 | 1 | 0 | 0 | -0.0408 | 0.2722 / 0.1516 | 7 | 0 | 1 | 0 | 2/2 |
| Calvert-Lewin (LEE) | 93 | 1 | 0 | 0 | -0.0751 | 0.0761 / 0.0761 | 1 | 0 | 0 | 0 | 0/0 |
| Wirtz (LIV) | 98 | 10 | 0 | 0.3857 | 1.1311 | 2.3206 / 1.1731 | 7 | 5 | 3 | 1 | 4/5 |
| Szoboszlai (LIV) | 98 | 9 | 0 | 0.078 | -0.0306 | 2.6093 / 2.1864 | 5 | 6 | 3 | 0 | 1/2 |
| Barnes (NEW) | 95 | 4 | 0 | 0.1752 | 1.8162 | 1.6099 / 0.6707 | 3 | 1 | 3 | 2 | 1/4 |
| Wissa (NEW) | 30 | 1 | 0 | 0 | 0.0527 | 0.334 / 0.2635 | 1 | 0 | 0 | 0 | 0/0 |
| Gibbs-White (NFO) | 95 | 6 | 1 | None | 0.2664 | None / None | 6 | 3 | 4 | 4 | 2/5 |
| Kinsky (TOT) | 94 | 0 | 0 | 0 | 0.017 | 0.0125 / 0.0125 | 0 | 0 | 0 | 0 | 0/0 |
| Silva (BOU) | 93 | 1 | 0 | 0 | 0.0765 | 0.7214 / 0.7214 | 1 | 0 | 1 | 0 | 0/0 |
| Tzolakis (HUL) | 95 | 2 | 0 | None | 0.0429 | None / None | 0 | 0 | 0 | 0 | 0/0 |

Team (PitchAPI): COV PPDA 9.43, field tilt 48.3, box entries 11, direct speed 2.77; IPS PPDA 7.05, field tilt 51.7, box entries 13, direct speed 3; HUL PPDA 11.95, field tilt 44.1, box entries 7, direct speed 3.16; NFO PPDA 7.15, field tilt 55.9, box entries 9, direct speed 2.35; CHE PPDA 9.83, field tilt 84.2, box entries 22, direct speed 1.69; CRY PPDA 16.87, field tilt 15.8, box entries 5, direct speed 2.43; MCI PPDA 11.82, field tilt 57.4, box entries 12, direct speed 2.09; LEE PPDA 7.06, field tilt 42.6, box entries 7, direct speed 1.91; LIV PPDA 7.07, field tilt 76.4, box entries 21, direct speed 2.87; SUN PPDA 12.54, field tilt 23.6, box entries 10, direct speed 2.53; AVL PPDA 9.85, field tilt 58.8, box entries 10, direct speed 2.3; EVE PPDA 10.65, field tilt 41.2, box entries 13, direct speed 2.5; NEW PPDA 7.8, field tilt 47.6, box entries 8, direct speed 2.99; MUN PPDA 7.84, field tilt 52.4, box entries 10, direct speed 2.43; BRE PPDA 13.26, field tilt 38.9, box entries 10, direct speed 2.63; ARS PPDA 10.79, field tilt 61.1, box entries 19, direct speed 2.41; BOU PPDA 10.76, field tilt 39.2, box entries 10, direct speed 3.12; BHA PPDA 6.04, field tilt 60.8, box entries 15, direct speed 3.28; TOT PPDA 6.49, field tilt 53.5, box entries 9, direct speed 1.79; FUL PPDA 14.09, field tilt 46.5, box entries 9, direct speed 2.15

## Tracked players — per-match facts (owned first, then pool)

| Player | Opp | Min FPL/US/FM | Pts | G/A | xG FPL / US / Opta | xA US / Opta | Shots (SoT) | KP | DefCon (CBI+R+T) | BPS/Bonus | Sub | Ref |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Jacquet (LIV) | v SUN | 90/—/— | 4 | 0/0 | 0.30 / — / — | — / — | — (—) | — | 10 (9+3+1) | 12/0 | 90 | — |
| De Cuyper (BHA) | @ BOU | 69/—/— | 5 | 0/0 | 0.02 / — / — | — / — | — (—) | — | 4 (1+2+3) | 21/0 | 69' | — |
| Van Hecke (TOT) | v FUL | 45/—/— | 0 | 0/0 | 0.02 / — / — | — / — | — (—) | — | 2 (2+5+0) | 3/0 | 45' | — |
| Konsa (ARS) | @ BRE | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Bogle (LEE) | @ MCI | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Haaland (MCI) | v LEE | 90/—/— | 8 | 1/0 | 0.57 / — / — | — / — | — (—) | — | 8 (4+4+0) | 35/2 | 90 | — |
| Isak (LIV) | v SUN | 90/—/— | 2 | 0/0 | 0.60 / — / — | — / — | — (—) | — | 3 (2+1+0) | 2/0 | 90 | — |
| Barry (EVE) | @ AVL | 81/—/— | 5 | 0/1 | 0.86 / — / — | — / — | — (—) | — | 1 (0+1+0) | 11/0 | 81' | — |
| Verbruggen (BHA) | @ BOU | 90/—/— | 10 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (1+9+0) | 37/3 | 90 | — |
| Trafford (LEE) | @ MCI | 90/—/— | 1 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (1+7+0) | 5/0 | 90 | — |
| Rogers (CHE) | v CRY | 90/—/— | 2 | 0/0 | 0.17 / — / — | — / — | — (—) | — | 3 (0+2+1) | 22/0 | 90 | — |
| Tavernier (BOU) | v BHA | 28/—/— | 1 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 5/0 | 28' | — |
| Rudoni (COV) | v IPS | 90/—/— | 10 | 0/1 | 0.17 / — / — | — / — | — (—) | — | 13 (6+6+1) | 40/2 | 90 | — |
| Manzambi (AVL) | v EVE | 84/—/— | 2 | 0/0 | 0.37 / — / — | — / — | — (—) | — | 2 (0+2+0) | 7/0 | 84' | — |
| Groß (BHA) | @ BOU | 90/—/— | 3 | 0/0 | 0.09 / — / — | — / — | — (—) | — | 11 (1+4+6) | 23/0 | 90 | — |
| Calafiori (ARS) [pool] | @ BRE | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Hill (BOU) [pool] | v BHA | 90/—/— | 8 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 20 (18+5+2) | 30/0 | 90 | — |
| Ajer (BRE) [pool] | v ARS | 90/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 4 (3+2+1) | 8/0 | 90 | — |
| Muharemović (LEE) [pool] | @ MCI | 90/—/— | 1 | 0/0 | 0.13 / — / — | — / — | — (—) | — | 7 (5+5+2) | 7/0 | 90 | — |
| Silva (BOU) [pool] | v BHA | 90/—/— | 9 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 18 (16+8+2) | 33/1 | 90 | — |
| Evanilson (BOU) [pool] | v BHA | 78/—/— | 2 | 0/0 | 0.10 / — / — | — / — | — (—) | — | 4 (2+2+0) | 5/0 | 78' | — |
| N.Jackson (AVL) [pool] | v EVE | 73/—/— | 2 | 0/0 | 0.18 / — / — | — / — | — (—) | — | 2 (0+1+1) | 6/0 | 73' | — |
| Calvert-Lewin (LEE) [pool] | @ MCI | 90/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 3 (0+3+0) | 7/0 | 90 | — |
| Wissa (NEW) [pool] | v MUN | 24/—/— | 1 | 0/0 | 0.07 / — / — | — / — | — (—) | — | 2 (0+1+1) | 5/0 | 24' | — |
| Kinsky (TOT) [pool] | v FUL | 90/—/— | 3 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (2+6+0) | 15/0 | 90 | — |
| Tzolakis (HUL) [pool] | v NFO | 90/—/— | 3 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (2+11+0) | 13/0 | 90 | — |
| Palmer (CHE) [pool] | v CRY | 90/—/— | 2 | 0/0 | 0.13 / — / — | — / — | — (—) | — | 3 (0+2+1) | 28/0 | 90 | — |
| Wirtz (LIV) [pool] | v SUN | 90/—/— | 10 | 1/0 | 0.23 / — / — | — / — | — (—) | — | 8 (1+6+1) | 48/3 | 90 | — |
| Szoboszlai (LIV) [pool] | v SUN | 90/—/— | 2 | 0/0 | 0.19 / — / — | — / — | — (—) | — | 6 (1+4+1) | 16/0 | 90 | — |
| Cherki (MCI) [pool] | v LEE | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Barnes (NEW) [pool] | v MUN | 90/—/— | 15 | 2/0 | 1.26 / — / — | — / — | — (—) | — | 4 (0+4+0) | 58/3 | 90 | — |
| Gibbs-White (NFO) [pool] | @ HUL | 90/—/— | 8 | 0/1 | 0.53 / — / — | — / — | — (—) | — | 4 (0+4+0) | 32/3 | 90 | — |

## Consistency flags

- Minutes disagree: none
- xG models differ by >0.25: none
- FPL points vs FotMob fantasy points: all equal

## Team level

- COV: Understat xG None goals None (A v None); FotMob ref None; 
- IPS: Understat xG None goals None (A v None); FotMob ref None; 
- HUL: Understat xG None goals None (A v None); FotMob ref None; 
- NFO: Understat xG None goals None (A v None); FotMob ref None; 
- CHE: Understat xG None goals None (A v None); FotMob ref None; 
- CRY: Understat xG None goals None (A v None); FotMob ref None; 
- MCI: Understat xG None goals None (A v None); FotMob ref None; 
- LEE: Understat xG None goals None (A v None); FotMob ref None; 
- LIV: Understat xG None goals None (A v None); FotMob ref None; 
- SUN: Understat xG None goals None (A v None); FotMob ref None; 
- AVL: Understat xG None goals None (A v None); FotMob ref None; 
- EVE: Understat xG None goals None (A v None); FotMob ref None; 
- NEW: Understat xG None goals None (A v None); FotMob ref None; 
- MUN: Understat xG None goals None (A v None); FotMob ref None; 
- BRE: Understat xG None goals None (A v None); FotMob ref None; 
- ARS: Understat xG None goals None (A v None); FotMob ref None; 
- BOU: Understat xG None goals None (A v None); FotMob ref None; 
- BHA: Understat xG None goals None (A v None); FotMob ref None; 
- TOT: Understat xG None goals None (A v None); FotMob ref None; 
- FUL: Understat xG None goals None (A v None); FotMob ref None; 

## Coverage C1–C19

| # | Status | Source | Note |
|---|---|---|---|
| C1 | OK | event/N/live minutes | official FPL minutes |
| C2 | MISSING | Understat (0/28) + FotMob/Opta (0/28) | SofaScore minutes are browser-only |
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
| C13 | PARTIAL | PitchAPI advanced/players (28/28 matched, 10/10 matches) — SCA, GCA, xT (possession value), progressive passes/carries, carries into box, take-ons, xG chain/build-up, xAG; team PPDA/field tilt | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; NULL = MISSING: xAG / xG chain / xG build-up empty for 1/10 matches (HUL v NFO) — re-pulled automatically by later runs (late-field refresh); PL id resolved from /v1/leagues: l_4WFCIZ |
| C14 | OK | event/N/live cards |  |
| C15 | MISSING | Understat shot list (X, Y, xG, result, situation, body, last action) + FotMob shotmap (xGOT) |  |
| C16 | MISSING | SofaScore /event/{id}/player/{pid}/heatmap — browser only | not scriptable; attended POST step or device-bound task |
| C17 | OK | fixtures/?event=N (opponent, venue) | archetype comes from the team profile (F5) |
| C18 | MISSING | FotMob tackles/interceptions/clearances/blocks/aerials/recoveries |  |
| C19 | MISSING | FotMob accurate crosses, dribbles, passes into final third | through balls, progressive carries, offsides per player: SofaScore (browser) or FBref (blocked) |
