# POST snapshot — GW17 (generated 2026-12-28T15:38:00Z, live)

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
| Verbruggen (BHA) | 94 | 0 | 0 | 0 | 0.0466 | 0.6026 / 0.6026 | 0 | 0 | 0 | 0 | 0/0 |
| Jacquet (LIV) | 95 | 0 | 0 | 0 | 0.1049 | 1.4277 / 1.4277 | 2 | 0 | 3 | 0 | 0/0 |
| Ajer (BRE) | 97 | 1 | 0 | 0 | 0.0625 | 0.233 / 0.233 | 5 | 1 | 1 | 0 | 0/0 |
| De Cuyper (BHA) | 80 | 12 | 1 | 0.9894 | 0.2495 | 2.2091 / 1.6604 | 2 | 4 | 0 | 0 | 0/0 |
| Ødegaard (ARS) | 95 | 5 | 1 | 0.249 | 0.3807 | 1.3424 / 1.3424 | 10 | 2 | 4 | 2 | 2/2 |
| Rogers (CHE) | 97 | 3 | 1 | 0.1812 | 0.006 | 1.8959 / 1.8959 | 5 | 1 | 3 | 0 | 3/5 |
| Groß (BHA) | 94 | 4 | 1 | 0.1195 | -0.0147 | 3.2508 / 2.4625 | 6 | 3 | 1 | 0 | 0/0 |
| Palmer (CHE) | 92 | 7 | 3 | 0.8537 | 0.5956 | 1.8707 / 1.8707 | 8 | 5 | 3 | 1 | 1/2 |
| Calvert-Lewin (LEE) | 93 | 1 | 0 | 0.0802 | -0.0483 | 0.1644 / 0.0802 | 2 | 1 | 1 | 0 | 0/0 |
| Haaland (MCI) | 98 | 3 | 1 | 0.1697 | 0.9059 | 1.9893 / 1.8075 | 3 | 1 | 0 | 0 | 0/1 |
| Thiago (BRE) | 97 | 1 | 0 | 0.0585 | -0.1284 | 0.677 / 0.3747 | 1 | 1 | 1 | 0 | 1/3 |
| Trafford (LEE) | 93 | 0 | 0 | 0 | 0.0169 | 0.0837 / 0.0837 | 0 | 0 | 0 | 0 | 0/0 |
| Bogle (LEE) | 93 | 3 | 0 | 0.0219 | 0.1157 | 0.2804 / 0.2142 | 3 | 1 | 1 | 0 | 2/6 |
| Tavernier (BOU) | 95 | 2 | 0 | 0.1431 | 0.1974 | 0.8236 / 0.8236 | 6 | 3 | 2 | 0 | 3/8 |
| O'Nien (SUN) | 93 | 1 | 1 | 0.0926 | 0.0274 | 0.3969 / 0.3969 | 1 | 0 | 0 | 0 | 0/0 |
| Calafiori (ARS) | 56 | 0 | 0 | 0 | 0.1486 | 0.5947 / 0.5947 | 3 | 1 | 3 | 0 | 0/0 |
| Havertz (ARS) | 85 | 0 | 0 | 0 | 0.7085 | 0.8681 / 0.4874 | 1 | 0 | 0 | 1 | 1/1 |
| Manzambi (AVL) | 93 | 6 | 1 | 0.7603 | 0.1649 | 1.5267 / 1.0241 | 3 | 3 | 6 | 3 | 1/6 |
| N.Jackson (AVL) | 76 | 2 | 0 | 0.0421 | 0.6353 | 0.8471 / 0.2216 | 0 | 0 | 1 | 1 | 0/1 |
| Wirtz (LIV) | 25 | 2 | 0 | 0.089 | 0.1615 | 0.378 / 0.378 | 3 | 4 | 2 | 0 | 1/2 |
| Szoboszlai (LIV) | 95 | 7 | 1 | 0.5729 | 0.1343 | 2.1158 / 1.1927 | 4 | 8 | 1 | 0 | 1/2 |
| Cherki (MCI) | 18 | 3 | 0 | 0 | -0.2983 | 0.4321 / 0.4321 | 0 | 1 | 0 | 0 | 2/4 |
| B.Fernandes (MUN) | 95 | 13 | 3 | 0.2382 | 0.0835 | 0.5806 / 0.5049 | 12 | 3 | 4 | 1 | 2/4 |
| Barnes (NEW) | 84 | 4 | 0 | 0.4806 | 0.3047 | 0.781 / 0.7183 | 2 | 1 | 3 | 2 | 1/4 |
| Vuskovic (BHA) | 94 | 1 | 0 | 0 | 0.0521 | 0.4527 / 0.2301 | 1 | 0 | 0 | 0 | 0/0 |
| Maddison (TOT) | 73 | 2 | 1 | 0.0253 | 0.3492 | 0.7075 / 0 | 2 | 0 | 1 | 0 | 0/1 |
| Hume (SUN) | 93 | 1 | 0 | 0 | -0.2478 | 0.7486 / 0.7003 | 1 | 0 | 0 | 0 | 0/0 |
| Tzolakis (HUL) | 95 | 0 | 0 | 0 | 0.0303 | 0.0421 / 0.0421 | 0 | 0 | 0 | 0 | 0/0 |

Team (PitchAPI): AVL PPDA 12.92, field tilt 62.1, box entries 16, direct speed 1.67; LEE PPDA 14.25, field tilt 37.9, box entries 7, direct speed 2.18; IPS PPDA 13.12, field tilt 39.5, box entries 6, direct speed 2.84; BRE PPDA 5.77, field tilt 60.5, box entries 13, direct speed 2.75; TOT PPDA 6.44, field tilt 41.4, box entries 11, direct speed 2.11; BOU PPDA 10.09, field tilt 58.6, box entries 16, direct speed 2.11; EVE PPDA 11.67, field tilt 68.5, box entries 14, direct speed 2.16; SUN PPDA 19.37, field tilt 31.5, box entries 6, direct speed 2.67; FUL PPDA 21, field tilt 39.6, box entries 6, direct speed 1.82; BHA PPDA 8.76, field tilt 60.4, box entries 12, direct speed 2.54; HUL PPDA 14.35, field tilt 30.5, box entries 10, direct speed 3.32; LIV PPDA 6.52, field tilt 69.5, box entries 20, direct speed 2.68; NEW PPDA 7.83, field tilt 53.4, box entries 13, direct speed 1.88; MCI PPDA 8.78, field tilt 46.6, box entries 13, direct speed 2.13; COV PPDA 17.53, field tilt 38.3, box entries 11, direct speed 2.7; CHE PPDA 8.6, field tilt 61.7, box entries 11, direct speed 1.66; MUN PPDA 11.23, field tilt 62.3, box entries 14, direct speed 2.75; NFO PPDA 8.49, field tilt 37.7, box entries 6, direct speed 3.16; CRY PPDA 14.24, field tilt 27.2, box entries 3, direct speed 2.6; ARS PPDA 8.96, field tilt 72.8, box entries 13, direct speed 1.85

## Tracked players — per-match facts (owned first, then pool)

| Player | Opp | Min FPL/US/FM | Pts | G/A | xG FPL / US / Opta | xA US / Opta | Shots (SoT) | KP | DefCon (CBI+R+T) | BPS/Bonus | Sub | Ref |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Jacquet (LIV) | @ HUL | 90/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 7 (7+4+0) | 9/0 | 90 | — |
| Ajer (BRE) | @ IPS | 90/—/— | 7 | 0/0 | 0.02 / — / — | — / — | — (—) | — | 6 (6+2+0) | 26/1 | 90 | — |
| De Cuyper (BHA) | @ FUL | 80/—/— | 10 | 0/1 | 0.00 / — / — | — / — | — (—) | — | 0 (0+3+0) | 36/1 | 80' | — |
| Bogle (LEE) | @ AVL | 90/—/— | 3 | 0/0 | 0.14 / — / — | — / — | — (—) | — | 12 (9+6+3) | 14/0 | 90 | — |
| O'Nien (SUN) | @ EVE | 90/—/— | 10 | 0/1 | 0.02 / — / — | — / — | — (—) | — | 7 (7+2+0) | 33/1 | 90 | — |
| Calvert-Lewin (LEE) | @ AVL | 90/—/— | 2 | 0/0 | 0.06 / — / — | — / — | — (—) | — | 3 (1+2+0) | 6/0 | 90 | — |
| Haaland (MCI) | @ NEW | 90/—/— | 12 | 1/1 | 0.75 / — / — | — / — | — (—) | — | 2 (0+2+0) | 48/3 | 90 | — |
| Thiago (BRE) | @ IPS | 90/—/— | 2 | 0/0 | 0.33 / — / — | — / — | — (—) | — | 9 (6+2+1) | 5/0 | 90 | — |
| Verbruggen (BHA) | @ FUL | 90/—/— | 7 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+9+0) | 30/0 | 90 | — |
| Trafford (LEE) | @ AVL | 90/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (2+7+0) | 13/0 | 90 | — |
| Ødegaard (ARS) | @ CRY | 90/—/— | 6 | 0/1 | 0.00 / — / — | — / — | — (—) | — | 4 (0+4+0) | 28/1 | 90 | — |
| Rogers (CHE) | @ COV | 90/—/— | 5 | 0/1 | 0.06 / — / — | — / — | — (—) | — | 8 (1+6+1) | 29/0 | 90 | — |
| Groß (BHA) | @ FUL | 90/—/— | 3 | 0/0 | 0.61 / — / — | — / — | — (—) | — | 8 (0+8+0) | 12/0 | 90 | — |
| Palmer (CHE) | @ COV | 90/—/— | 6 | 0/1 | 0.09 / — / — | — / — | — (—) | — | 2 (1+0+1) | 31/1 | 90 | — |
| Tavernier (BOU) | @ TOT | 90/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 10 (2+6+2) | 18/0 | 90 | — |
| Calafiori (ARS) [pool] | @ CRY | 56/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 1 (0+4+1) | 5/0 | 56' | — |
| Vuskovic (BHA) [pool] | @ FUL | 90/—/— | 8 | 0/0 | 0.10 / — / — | — / — | — (—) | — | 14 (13+1+1) | 28/0 | 90 | — |
| Hume (SUN) [pool] | @ EVE | 90/—/— | 5 | 0/0 | 0.04 / — / — | — / — | — (—) | — | 6 (4+2+2) | 15/0 | 90 | — |
| Havertz (ARS) [pool] | @ CRY | 85/—/— | 9 | 1/0 | 0.55 / — / — | — / — | — (—) | — | 1 (1+0+0) | 34/3 | 85' | — |
| N.Jackson (AVL) [pool] | v LEE | 76/—/— | 9 | 1/0 | 0.63 / — / — | — / — | — (—) | — | 6 (2+3+1) | 38/3 | 76' | — |
| Wissa (NEW) [pool] | v MCI | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Tzolakis (HUL) [pool] | v LIV | 90/—/— | 4 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (2+10+0) | 22/0 | 90 | — |
| Manzambi (AVL) [pool] | v LEE | 90/—/— | 8 | 0/1 | 0.29 / — / — | — / — | — (—) | — | 8 (1+6+1) | 35/2 | 90 | — |
| Wirtz (LIV) [pool] | @ HUL | 19/—/— | 1 | 0/0 | 0.05 / — / — | — / — | — (—) | — | 1 (0+1+0) | 5/0 | 19' | — |
| Szoboszlai (LIV) [pool] | @ HUL | 90/—/— | 10 | 0/1 | 0.36 / — / — | — / — | — (—) | — | 12 (3+6+3) | 32/3 | 90 | — |
| Cherki (MCI) [pool] | @ NEW | 9/—/— | 0 | 0/0 | 0.31 / — / — | — / — | — (—) | — | 4 (0+3+1) | 4/0 | 9' | — |
| B.Fernandes (MUN) [pool] | v NFO | 90/—/— | 6 | 0/1 | 0.17 / — / — | — / — | — (—) | — | 10 (4+4+2) | 31/1 | 90 | — |
| Barnes (NEW) [pool] | v MCI | 84/—/— | 2 | 0/0 | 0.04 / — / — | — / — | — (—) | — | 6 (0+5+1) | 21/0 | 84' | — |
| Maddison (TOT) [pool] | v BOU | 73/—/— | 10 | 1/0 | 0.70 / — / — | — / — | — (—) | — | 7 (2+2+3) | 35/2 | 73' | — |

## Consistency flags

- Minutes disagree: none
- xG models differ by >0.25: none
- FPL points vs FotMob fantasy points: all equal

## Team level

- AVL: Understat xG None goals None (A v None); FotMob ref None; 
- LEE: Understat xG None goals None (A v None); FotMob ref None; 
- IPS: Understat xG None goals None (A v None); FotMob ref None; 
- BRE: Understat xG None goals None (A v None); FotMob ref None; 
- TOT: Understat xG None goals None (A v None); FotMob ref None; 
- BOU: Understat xG None goals None (A v None); FotMob ref None; 
- EVE: Understat xG None goals None (A v None); FotMob ref None; 
- SUN: Understat xG None goals None (A v None); FotMob ref None; 
- FUL: Understat xG None goals None (A v None); FotMob ref None; 
- BHA: Understat xG None goals None (A v None); FotMob ref None; 
- HUL: Understat xG None goals None (A v None); FotMob ref None; 
- LIV: Understat xG None goals None (A v None); FotMob ref None; 
- NEW: Understat xG None goals None (A v None); FotMob ref None; 
- MCI: Understat xG None goals None (A v None); FotMob ref None; 
- COV: Understat xG None goals None (A v None); FotMob ref None; 
- CHE: Understat xG None goals None (A v None); FotMob ref None; 
- MUN: Understat xG None goals None (A v None); FotMob ref None; 
- NFO: Understat xG None goals None (A v None); FotMob ref None; 
- CRY: Understat xG None goals None (A v None); FotMob ref None; 
- ARS: Understat xG None goals None (A v None); FotMob ref None; 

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
| C13 | OK | PitchAPI advanced/players (28/28 matched, 10/10 matches) — SCA, GCA, xT (possession value), progressive passes/carries, carries into box, take-ons, xG chain/build-up, xAG; team PPDA/field tilt | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; PL id resolved from /v1/leagues: l_4WFCIZ |
| C14 | OK | event/N/live cards |  |
| C15 | MISSING | Understat shot list (X, Y, xG, result, situation, body, last action) + FotMob shotmap (xGOT) |  |
| C16 | MISSING | SofaScore /event/{id}/player/{pid}/heatmap — browser only | not scriptable; attended POST step or device-bound task |
| C17 | OK | fixtures/?event=N (opponent, venue) | archetype comes from the team profile (F5) |
| C18 | MISSING | FotMob tackles/interceptions/clearances/blocks/aerials/recoveries |  |
| C19 | MISSING | FotMob accurate crosses, dribbles, passes into final third | through balls, progressive carries, offsides per player: SofaScore (browser) or FBref (blocked) |
