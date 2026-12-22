# POST snapshot — GW16 (generated 2026-12-22T13:30:50Z, live)

## ⛔ GATE: HOLD — 6 item(s)

| # | Param | Status | What is needed |
|---|---|---|---|
| 1 | C2 | MISSING | SofaScore minutes are browser-only |
| 2 | C11 | PARTIAL | three models; FotMob and SofaScore share the Opta feed — count them as ONE provider |
| 3 | C12 | MISSING | confirm |
| 4 | C13b | MISSING | confirm |
| 5 | C15 | MISSING | confirm |
| 6 | C18 | MISSING | confirm |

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
| Verbruggen (BHA) | 94 | 0 | 0 | 0 | 0.0241 | 1.4009 / 1.4009 | 0 | 0 | 0 | 0 | 0/0 |
| O'Nien (SUN) | 96 | 3 | 0 | 0.0331 | 0.0277 | 0.634 / 0.6009 | 3 | 0 | 1 | 0 | 0/0 |
| Bogle (LEE) | 98 | 1 | 0 | 0.1854 | 0.0784 | 2.9143 / 2.9143 | 2 | 1 | 1 | 0 | 0/0 |
| De Cuyper (BHA) | 86 | 10 | 3 | 0.8623 | -0.1891 | 2.7108 / 2.1237 | 4 | 2 | 0 | 0 | 0/1 |
| Ødegaard (ARS) | 82 | 4 | 0 | 0.0283 | -0.0179 | 0.8344 / 0.825 | 1 | 4 | 1 | 0 | 1/2 |
| Rogers (CHE) | 100 | 6 | 0 | 0.0955 | -0.0599 | 0.5813 / 0.4217 | 3 | 3 | 2 | 2 | 3/5 |
| Groß (BHA) | 94 | 7 | 0 | 0.6997 | 1.7798 | 3.4769 / 2.9596 | 10 | 10 | 1 | 0 | 0/1 |
| Palmer (CHE) | 39 | 3 | 0 | 0.1942 | 0.0467 | 0.5069 / 0.5069 | 3 | 2 | 3 | 0 | 0/1 |
| Tavernier (BOU) | 80 | 8 | 0 | 0.0931 | -0.1485 | 1.1409 / 1.0203 | 2 | 3 | 1 | 0 | 0/0 |
| Calvert-Lewin (LEE) | 93 | 4 | 1 | 0.0564 | 0.4922 | 3.6149 / 0.1785 | 1 | 0 | 1 | 0 | 0/0 |
| Haaland (MCI) | 96 | 3 | 0 | 0.1374 | 0.7348 | 1.5377 / 0.2967 | 1 | 1 | 2 | 1 | 1/3 |
| Trafford (LEE) | 98 | 0 | 0 | 0 | 0.0157 | 0.011 / 0.011 | 0 | 0 | 0 | 0 | 0/0 |
| Jacquet (LIV) | 96 | 2 | 0 | 0 | 0.0189 | 1.2728 / 1.2039 | 1 | 0 | 2 | 0 | 0/0 |
| Ajer (BRE) | 96 | 7 | 0 | 0.1716 | 0.1871 | 1.2838 / 1.2838 | 5 | 2 | 1 | 0 | 1/1 |
| Thiago (BRE) | 80 | 3 | 1 | 0.3015 | 0.0489 | 0.7938 / 0.3914 | 1 | 0 | 2 | 1 | 0/0 |
| Alysson (AVL) | 72 | 1 | 0 | 0 | 1.3126 | 1.0499 / 0.0339 | 0 | 0 | 0 | 0 | 1/1 |
| Hill (BOU) | 95 | 2 | 1 | 0.4874 | 0.152 | 1.0207 / 1.0207 | 4 | 2 | 0 | 0 | 0/0 |
| O.Dango (BRE) | 62 | 1 | 0 | 0.25 | 0.8138 | 0.6849 / 0.3145 | 2 | 1 | 2 | 0 | 0/0 |
| Gomez (BHA) | 79 | 8 | 0 | 0.3916 | 2.0867 | 2.7343 / 2.2883 | 8 | 2 | 0 | 3 | 0/2 |
| João Pedro (CHE) | 39 | 1 | 0 | 0 | -0.2296 | 0.3307 / 0.29 | 0 | 0 | 0 | 0 | 0/1 |
| N.Jackson (AVL) | 87 | 3 | 0 | 0.4376 | 0.1836 | 1.6058 / 1.0499 | 2 | 2 | 3 | 0 | 1/2 |
| Muharemović (LEE) | 98 | 1 | 0 | 0.082 | 0.1853 | 0.2605 / 0.2605 | 5 | 1 | 2 | 0 | 0/0 |
| Wirtz (LIV) | 95 | 8 | 0 | 0.2456 | 0.1407 | 1.419 / 1.2053 | 5 | 3 | 0 | 0 | 1/3 |
| Szoboszlai (LIV) | 77 | 5 | 0 | 0.0529 | -0.1744 | 1.1098 / 1.0409 | 2 | 2 | 4 | 1 | 0/0 |
| Cherki (MCI) | 82 | 8 | 1 | 0.1555 | -0.0485 | 1.7067 / 1.2776 | 4 | 6 | 1 | 2 | 1/2 |
| Hall (NEW) | 96 | 5 | 1 | 0.1052 | -0.0713 | 1.0754 / 1.0008 | 2 | 3 | 1 | 0 | 1/2 |
| Barnes (NEW) | 96 | 6 | 1 | 0.3059 | 1.9008 | 0.9522 / 0.6379 | 7 | 2 | 5 | 1 | 0/1 |
| Wissa (NEW) | 20 | 1 | 0 | 0 | -0.0565 | 0.3171 / 0.2975 | 0 | 0 | 0 | 1 | 0/1 |
| Gibbs-White (NFO) | 94 | 10 | 0 | 0.9875 | 0.6128 | 2.3159 / 1.4762 | 6 | 5 | 7 | 3 | 2/6 |
| Silva (BOU) | 95 | 2 | 0 | 0.0199 | 0.8364 | 1.2628 / 0.7754 | 3 | 1 | 1 | 0 | 0/0 |
| Tzolakis (HUL) | 96 | 0 | 0 | 0 | 0.0295 | 0.0195 / 0.0195 | 0 | 0 | 0 | 0 | 0/0 |

Team (PitchAPI): BRE PPDA 13.87, field tilt 41.1, box entries 6, direct speed 2.37; NEW PPDA 8.48, field tilt 58.9, box entries 16, direct speed 3.1; MCI PPDA 6.41, field tilt 84.9, box entries 33, direct speed 1.84; HUL PPDA 18.77, field tilt 15.1, box entries 2, direct speed 3.57; BOU PPDA 7.96, field tilt 81.1, box entries 13, direct speed 1.9; COV PPDA 16.17, field tilt 18.9, box entries 5, direct speed 4.66; LEE PPDA 10.76, field tilt 62.5, box entries 8, direct speed 1.66; FUL PPDA 17.14, field tilt 37.5, box entries 6, direct speed 2.09; LIV PPDA 11.15, field tilt 51.9, box entries 11, direct speed 2.97; TOT PPDA 13.52, field tilt 48.1, box entries 13, direct speed 2.01; BHA PPDA 9.52, field tilt 75.7, box entries 21, direct speed 1.82; IPS PPDA 21.43, field tilt 24.3, box entries 8, direct speed 2.58; NFO PPDA 10.69, field tilt 56.4, box entries 20, direct speed 2.29; EVE PPDA 16.72, field tilt 43.6, box entries 7, direct speed 2.1; SUN PPDA 12.19, field tilt 65.6, box entries 9, direct speed 2.72; CRY PPDA 11.1, field tilt 34.4, box entries 4, direct speed 2.1; ARS PPDA 13.89, field tilt 45.2, box entries 12, direct speed 1.71; MUN PPDA 13.25, field tilt 54.8, box entries 11, direct speed 1.81; CHE PPDA 7.14, field tilt 78.4, box entries 21, direct speed 2.74; AVL PPDA 11.91, field tilt 21.6, box entries 9, direct speed 2.82

## Tracked players — per-match facts (owned first, then pool)

| Player | Opp | Min FPL/US/FM | Pts | G/A | xG FPL / US / Opta | xA US / Opta | Shots (SoT) | KP | DefCon (CBI+R+T) | BPS/Bonus | Sub | Ref |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| O'Nien (SUN) | v CRY | 90/—/— | 1 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 8 (7+9+1) | 12/0 | 90 | — |
| Bogle (LEE) | v FUL | 90/—/— | 7 | 0/0 | 0.30 / — / — | — / — | — (—) | — | 6 (5+5+1) | 28/1 | 90 | — |
| De Cuyper (BHA) | v IPS | 86/—/— | 14 | 0/2 | 0.55 / — / — | — / — | — (—) | — | 3 (1+3+2) | 51/2 | 86' | — |
| Jacquet (LIV) | v TOT | 90/—/— | 3 | 0/0 | 0.05 / — / — | — / — | — (—) | — | 13 (10+4+3) | 11/0 | 90 | — |
| Ajer (BRE) | v NEW | 90/—/— | 2 | 0/0 | 0.17 / — / — | — / — | — (—) | — | 12 (12+0+0) | 3/0 | 90 | — |
| Calvert-Lewin (LEE) | v FUL | 90/—/— | 11 | 2/0 | 2.56 / — / — | — / — | — (—) | — | 3 (1+1+1) | 54/3 | 90 | — |
| Haaland (MCI) | v HUL | 90/—/— | 13 | 2/0 | 1.17 / — / — | — / — | — (—) | — | 3 (2+1+0) | 61/3 | 90 | — |
| Thiago (BRE) | v NEW | 80/—/— | 5 | 0/1 | 0.37 / — / — | — / — | — (—) | — | 4 (1+1+2) | 15/0 | 80' | — |
| Verbruggen (BHA) | v IPS | 90/—/— | 8 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+12+0) | 41/1 | 90 | — |
| Trafford (LEE) | v FUL | 90/—/— | 6 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+8+0) | 25/0 | 90 | — |
| Ødegaard (ARS) | v MUN | 82/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 2 (0+1+1) | 13/0 | 82' | — |
| Rogers (CHE) | v AVL | 90/—/— | 2 | 0/0 | 0.10 / — / — | — / — | — (—) | — | 3 (1+1+1) | 20/0 | 90 | — |
| Groß (BHA) | v IPS | 90/—/— | 8 | 1/0 | 0.06 / — / — | — / — | — (—) | — | 2 (1+1+0) | 37/0 | 90 | — |
| Palmer (CHE) | v AVL | 28/—/— | 1 | 0/0 | 0.17 / — / — | — / — | — (—) | — | 6 (0+6+0) | 9/0 | 28' | — |
| Tavernier (BOU) | v COV | 80/—/— | 3 | 0/0 | 0.11 / — / — | — / — | — (—) | — | 4 (1+3+0) | 16/0 | 80' | — |
| Calafiori (ARS) [pool] | v MUN | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Hill (BOU) [pool] | v COV | 90/—/— | 5 | 0/1 | 0.02 / — / — | — / — | — (—) | — | 4 (4+3+0) | 21/0 | 90 | — |
| Muharemović (LEE) [pool] | v FUL | 90/—/— | 6 | 0/0 | 0.02 / — / — | — / — | — (—) | — | 5 (5+2+0) | 23/0 | 90 | — |
| Hall (NEW) [pool] | @ BRE | 90/—/— | 7 | 0/1 | 0.00 / — / — | — / — | — (—) | — | 11 (9+4+2) | 25/0 | 90 | — |
| Silva (BOU) [pool] | v COV | 90/—/— | 10 | 1/0 | 0.93 / — / — | — / — | — (—) | — | 5 (3+4+2) | 24/2 | 90 | — |
| João Pedro (CHE) [pool] | v AVL | 28/—/— | 1 | 0/0 | 0.03 / — / — | — / — | — (—) | — | 0 (0+0+0) | 2/0 | 28' | — |
| N.Jackson (AVL) [pool] | @ CHE | 87/—/— | 2 | 0/0 | 0.14 / — / — | — / — | — (—) | — | 5 (0+2+3) | 11/0 | 87' | — |
| Wissa (NEW) [pool] | @ BRE | 13/—/— | 0 | 0/0 | 0.03 / — / — | — / — | — (—) | — | 2 (0+1+1) | 3/0 | 13' | — |
| Tzolakis (HUL) [pool] | @ MCI | 90/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+8+0) | 3/0 | 90 | — |
| Alysson (AVL) [pool] | @ CHE | 72/—/— | 15 | 2/0 | 0.88 / — / — | — / — | — (—) | — | 2 (1+1+0) | 45/3 | 72' | — |
| O.Dango (BRE) [pool] | v NEW | 62/—/— | 7 | 1/0 | 0.39 / — / — | — / — | — (—) | — | 6 (2+3+1) | 30/0 | 62' | — |
| Gomez (BHA) [pool] | v IPS | 79/—/— | 16 | 2/0 | 0.49 / — / — | — / — | — (—) | — | 8 (3+4+1) | 64/3 | 79' | — |
| Wirtz (LIV) [pool] | v TOT | 90/—/— | 6 | 0/1 | 0.24 / — / — | — / — | — (—) | — | 7 (1+5+1) | 28/1 | 90 | — |
| Szoboszlai (LIV) [pool] | v TOT | 77/—/— | 2 | 0/0 | 0.01 / — / — | — / — | — (—) | — | 4 (2+2+0) | 15/0 | 77' | — |
| Cherki (MCI) [pool] | v HUL | 83/—/— | 3 | 0/0 | 0.17 / — / — | — / — | — (—) | — | 4 (0+4+0) | 21/0 | 83' | — |
| Barnes (NEW) [pool] | @ BRE | 90/—/— | 18 | 2/1 | 0.47 / — / — | — / — | — (—) | — | 7 (2+3+2) | 67/3 | 90 | — |
| Gibbs-White (NFO) [pool] | v EVE | 90/—/— | 2 | 0/0 | 0.06 / — / — | — / — | — (—) | — | 4 (0+4+0) | 27/0 | 90 | — |

## Consistency flags

- Minutes disagree: none
- xG models differ by >0.25: none
- FPL points vs FotMob fantasy points: all equal

## Team level

- BRE: Understat xG None goals None (A v None); FotMob ref None; 
- NEW: Understat xG None goals None (A v None); FotMob ref None; 
- MCI: Understat xG None goals None (A v None); FotMob ref None; 
- HUL: Understat xG None goals None (A v None); FotMob ref None; 
- BOU: Understat xG None goals None (A v None); FotMob ref None; 
- COV: Understat xG None goals None (A v None); FotMob ref None; 
- LEE: Understat xG None goals None (A v None); FotMob ref None; 
- FUL: Understat xG None goals None (A v None); FotMob ref None; 
- LIV: Understat xG None goals None (A v None); FotMob ref None; 
- TOT: Understat xG None goals None (A v None); FotMob ref None; 
- BHA: Understat xG None goals None (A v None); FotMob ref None; 
- IPS: Understat xG None goals None (A v None); FotMob ref None; 
- NFO: Understat xG None goals None (A v None); FotMob ref None; 
- EVE: Understat xG None goals None (A v None); FotMob ref None; 
- SUN: Understat xG None goals None (A v None); FotMob ref None; 
- CRY: Understat xG None goals None (A v None); FotMob ref None; 
- ARS: Understat xG None goals None (A v None); FotMob ref None; 
- MUN: Understat xG None goals None (A v None); FotMob ref None; 
- CHE: Understat xG None goals None (A v None); FotMob ref None; 
- AVL: Understat xG None goals None (A v None); FotMob ref None; 

## Coverage C1–C19

| # | Status | Source | Note |
|---|---|---|---|
| C1 | OK | event/N/live minutes | official FPL minutes |
| C2 | MISSING | Understat (0/31) + FotMob/Opta (0/31) | SofaScore minutes are browser-only |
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
| C13 | OK | PitchAPI advanced/players (31/31 matched, 10/10 matches) — SCA, GCA, xT (possession value), progressive passes/carries, carries into box, take-ons, xG chain/build-up, xAG; team PPDA/field tilt | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; PL id resolved from /v1/leagues: l_4WFCIZ |
| C14 | OK | event/N/live cards |  |
| C15 | MISSING | Understat shot list (X, Y, xG, result, situation, body, last action) + FotMob shotmap (xGOT) |  |
| C16 | MISSING | SofaScore /event/{id}/player/{pid}/heatmap — browser only | not scriptable; attended POST step or device-bound task |
| C17 | OK | fixtures/?event=N (opponent, venue) | archetype comes from the team profile (F5) |
| C18 | MISSING | FotMob tackles/interceptions/clearances/blocks/aerials/recoveries |  |
| C19 | MISSING | FotMob accurate crosses, dribbles, passes into final third | through balls, progressive carries, offsides per player: SofaScore (browser) or FBref (blocked) |
