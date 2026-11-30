# POST snapshot — GW12 (generated 2026-11-30T18:24:19Z, live)

## ⛔ GATE: HOLD — 5 item(s)

| # | Param | Status | What is needed |
|---|---|---|---|
| 1 | C2 | PARTIAL | SofaScore minutes are browser-only |
| 2 | C11 | PARTIAL | three models; FotMob and SofaScore share the Opta feed — count them as ONE provider |
| 3 | C13 | PARTIAL | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; NULL = MISSING: xAG / xG chain / xG build-up empty for 5/10 matches (BHA v NEW, IPS v AVL, LEE v COV, NFO v CHE, MUN v BRE) — re-pulled automatically by later runs (late-field refresh); PL id resolved from /v1/leagues: l_4WFCIZ |
| 4 | C13b | MISSING | confirm |
| 5 | C15 | PARTIAL | confirm |

### Expected — accepted states, no decision needed (never ask about these)

| Param | Tag | Runner sees | Why it is expected |
|---|---|---|---|
| C5 | EXPECTED — FEEDER | PARTIAL | starter baseline (last-3 ×3, older ×1, injured excluded, contested slots) is computed by gen.py from SofaScore lineups; not a runner item |
| C16 | EXPECTED — FEEDER | MISSING | per-match heat maps for every player come from the SofaScore feeder (Block B-ext); the runner cannot reach SofaScore |
| C19 | EXPECTED — FEEDER | PARTIAL | through balls, progressive carries, offsides per player come from the SofaScore feeder ext stats; the runner's FotMob part is the cross-check |

Sources: Understat clubs 0/20, FotMob matches 10/10.

## PitchAPI (C13) — creation and progression, last GW

| Player | Min | SCA | GCA | xAG | xT off | xG chain / build-up | Prog passes | Into box | Prog carries | Carries into box | Take-ons |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Trafford (LEE) | 93 | 0 | 0 | None | -0.0044 | None / None | 0 | 0 | 1 | 0 | 0/0 |
| De Cuyper (BHA) | 95 | 8 | 0 | None | 0.1966 | None / None | 10 | 6 | 2 | 0 | 0/0 |
| Calafiori (ARS) | 45 | 1 | 0 | 0.0232 | -0.0101 | 0.0232 / 0.0232 | 0 | 0 | 1 | 0 | 0/0 |
| Konsa (ARS) | 97 | 0 | 0 | 0 | 0.0421 | 1.6381 / 1.6381 | 1 | 0 | 0 | 0 | 0/0 |
| Van Hecke (TOT) | 96 | 1 | 0 | 0 | 0.5664 | 0.9531 / 0.9531 | 5 | 0 | 7 | 0 | 0/0 |
| Bogle (LEE) | 93 | 1 | 0 | None | -0.132 | None / None | 1 | 0 | 3 | 0 | 2/4 |
| Groß (BHA) | 95 | 10 | 0 | None | -0.2438 | None / None | 7 | 3 | 3 | 0 | 0/0 |
| Manzambi (AVL) | 93 | 6 | 1 | None | 0.2029 | None / None | 4 | 0 | 6 | 2 | 4/6 |
| Tavernier (BOU) | 96 | 4 | 0 | 0.0769 | 0.6351 | 1.7392 / 1.3662 | 2 | 2 | 1 | 1 | 1/2 |
| Isak (LIV) | 93 | 5 | 0 | 0.1829 | -0.1936 | 0.9955 / 0.9955 | 2 | 1 | 1 | 3 | 1/2 |
| Barry (EVE) | 92 | 1 | 0 | 0 | 0.0008 | 0.3174 / 0.1181 | 2 | 1 | 3 | 0 | 0/1 |
| Verbruggen (BHA) | 95 | 0 | 0 | None | 0.069 | None / None | 2 | 0 | 0 | 0 | 0/0 |
| Haaland (MCI) | 97 | 2 | 0 | 0 | 0.7038 | 0.6161 / 0.0587 | 0 | 1 | 2 | 0 | 1/1 |
| Rudoni (COV) | 62 | 2 | 0 | None | -0.0586 | None / None | 4 | 0 | 0 | 0 | 1/3 |
| Rogers (CHE) | 95 | 5 | 1 | None | -0.0198 | None / None | 1 | 0 | 2 | 3 | 0/5 |
| Havertz (ARS) | 97 | 0 | 0 | 0 | 0.4986 | 1.5957 / 1.5053 | 0 | 0 | 3 | 0 | 0/2 |
| Hill (BOU) | 96 | 1 | 0 | 0 | 0.1549 | 1.2758 / 1.2758 | 5 | 0 | 0 | 0 | 0/0 |
| Evanilson (BOU) | 84 | 3 | 1 | 0.2914 | 0.0677 | 0.9961 / 0.7047 | 1 | 1 | 0 | 0 | 0/1 |
| Kelleher (BRE) | 94 | 0 | 0 | None | 0.0386 | None / None | 0 | 0 | 0 | 0 | 0/0 |
| Ajer (BRE) | 94 | 0 | 0 | None | 0.9574 | None / None | 0 | 0 | 0 | 0 | 1/1 |
| Palmer (CHE) | 95 | 2 | 1 | None | 0.0025 | None / None | 0 | 1 | 3 | 0 | 2/3 |
| N.Jackson (AVL) | 82 | 2 | 0 | None | -0.2429 | None / None | 2 | 1 | 3 | 1 | 4/5 |
| Muharemović (LEE) | 93 | 1 | 0 | None | 0.0252 | None / None | 3 | 0 | 1 | 0 | 0/0 |
| Calvert-Lewin (LEE) | 76 | 2 | 0 | None | 0.6754 | None / None | 1 | 1 | 1 | 0 | 1/1 |
| Wirtz (LIV) | 88 | 8 | 1 | 0.2091 | 0.0601 | 1.3929 / 1.3929 | 8 | 1 | 1 | 0 | 0/1 |
| Szoboszlai (LIV) | 93 | 10 | 0 | 0.2182 | 0.7638 | 1.353 / 1.215 | 5 | 4 | 2 | 0 | 0/3 |
| Barnes (NEW) | 95 | 1 | 1 | None | 0.1962 | None / None | 3 | 2 | 2 | 2 | 0/1 |
| Wissa (NEW) | 29 | 0 | 0 | None | 0.0054 | None / None | 0 | 0 | 1 | 0 | 0/0 |
| Gibbs-White (NFO) | 95 | 2 | 0 | None | 1.2216 | None / None | 2 | 1 | 1 | 1 | 0/2 |
| Tzolakis (HUL) | 96 | 1 | 0 | 0.4062 | 0.0412 | 0.7166 / 0.7166 | 0 | 0 | 0 | 0 | 0/0 |

Team (PitchAPI): NFO PPDA 12.12, field tilt 42.3, box entries 6, direct speed 2.83; CHE PPDA 9.52, field tilt 57.7, box entries 5, direct speed 1.7; LEE PPDA 8.92, field tilt 58.8, box entries 14, direct speed 2.29; COV PPDA 11.72, field tilt 41.2, box entries 3, direct speed 2.39; BRE PPDA 10.9, field tilt 35.6, box entries 11, direct speed 3.56; AVL PPDA 7.75, field tilt 59.6, box entries 14, direct speed 1.96; EVE PPDA 13.59, field tilt 37, box entries 10, direct speed 2.55; LIV PPDA 7.96, field tilt 63, box entries 19, direct speed 2.02; BHA PPDA 6.73, field tilt 71, box entries 15, direct speed 2.67; NEW PPDA 11.12, field tilt 29, box entries 10, direct speed 3.44; HUL PPDA 15.39, field tilt 31.7, box entries 4, direct speed 4.18; BOU PPDA 11.03, field tilt 57.5, box entries 8, direct speed 2.51; TOT PPDA 7.3, field tilt 83.1, box entries 20, direct speed 1.83; ARS PPDA 8.22, field tilt 54.3, box entries 18, direct speed 1.94; MCI PPDA 10.81, field tilt 45.7, box entries 13, direct speed 2.14; MUN PPDA 7.76, field tilt 64.4, box entries 16, direct speed 2.48; IPS PPDA 8.81, field tilt 40.4, box entries 9, direct speed 2.89; SUN PPDA 25.72, field tilt 16.9, box entries 4, direct speed 3.78; FUL PPDA 10.94, field tilt 42.5, box entries 10, direct speed 2.16; CRY PPDA 6.15, field tilt 68.3, box entries 17, direct speed 2.4

## Tracked players — per-match facts (owned first, then pool)

| Player | Opp | Min FPL/US/FM | Pts | G/A | xG FPL / US / Opta | xA US / Opta | Shots (SoT) | KP | DefCon (CBI+R+T) | BPS/Bonus | Sub | Ref |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| De Cuyper (BHA) | v NEW | 90/—/90 | 2 | 0/0 | 0.18 / — / 0.18 | — / 0.18 | 3 (0) | 2 | 1 (0+1+1) | 2/0 | 90 | Simon Hooper |
| Calafiori (ARS) | v MCI | 45/—/45 | 0 | 0/0 | 0.00 / — / None | — / 0.01 | None (None) | 1 | 3 (2+0+1) | -4/0 | 45' | John Brooks |
| Konsa (ARS) | v MCI | 90/—/90 | 1 | 0/0 | 0.00 / — / None | — / 0.01 | None (None) | 0 | 6 (5+5+1) | 8/0 | 90 | John Brooks |
| Van Hecke (TOT) | @ SUN | 90/—/90 | 7 | 0/0 | 0.02 / — / 0.02 | — / 0.11 | 1 (0) | 0 | 9 (8+4+1) | 29/1 | 90 | Peter Bankes |
| Bogle (LEE) | v COV | 90/—/90 | 5 | 0/0 | 0.59 / — / 0.59 | — / 0.04 | 3 (1) | 0 | 3 (1+2+2) | 14/0 | 90 | Paul Tierney |
| Isak (LIV) | @ EVE | 90/—/90 | 2 | 0/0 | 0.68 / — / 0.68 | — / 0.22 | 3 (0) | 2 | 3 (2+1+0) | 3/0 | 90 | Michael Oliver |
| Barry (EVE) | v LIV | 90/—/89 | 2 | 0/0 | 0.16 / — / 0.16 | — / 0.02 | 2 (0) | 0 | 5 (1+4+0) | 3/0 | 90 | Michael Oliver |
| Haaland (MCI) | @ ARS | 90/—/90 | 9 | 1/0 | 0.37 / — / 0.37 | — / 0.03 | 4 (2) | 0 | 8 (3+4+1) | 36/3 | 90 | John Brooks |
| Trafford (LEE) | v COV | 90/—/90 | 7 | 0/0 | 0.00 / — / None | — / None | None (None) | None | 0 (1+12+0) | 32/0 | 90 | Paul Tierney |
| Verbruggen (BHA) | v NEW | 90/—/90 | 2 | 0/0 | 0.00 / — / None | — / 0.01 | None (None) | None | 0 (2+9+0) | 8/0 | 90 | Simon Hooper |
| Groß (BHA) | v NEW | 90/—/90 | 2 | 0/0 | 0.46 / — / 0.46 | — / 0.19 | 4 (1) | 3 | 7 (1+6+0) | 9/0 | 90 | Simon Hooper |
| Manzambi (AVL) | @ IPS | 90/—/90 | 9 | 0/1 | 0.19 / — / 0.19 | — / 0.39 | 5 (1) | 2 | 14 (1+6+7) | 39/2 | 90 | Michael Salisbury |
| Tavernier (BOU) | @ FUL | 90/—/90 | 10 | 1/0 | 0.37 / — / 0.37 | — / 0.2 | 3 (2) | 2 | 5 (1+3+1) | 38/3 | 90 | Stuart Attwell |
| Rudoni (COV) | @ LEE | 62/—/63 | 2 | 0/0 | 0.00 / — / None | — / 0.02 | None (None) | 1 | 6 (2+4+0) | 10/0 | 62' | Paul Tierney |
| Rogers (CHE) | @ NFO | 90/—/90 | 2 | 0/0 | 0.12 / — / 0.12 | — / 0.14 | 2 (0) | 2 | 3 (1+2+0) | 10/0 | 90 | Andy Madley |
| Hill (BOU) [pool] | @ FUL | 90/—/90 | 4 | 0/0 | 0.00 / — / None | — / 0.02 | None (None) | 0 | 15 (13+4+2) | 10/0 | 90 | Stuart Attwell |
| Ajer (BRE) [pool] | @ MUN | 90/—/90 | 14 | 1/0 | 0.66 / — / 0.66 | — / None | 1 (1) | 0 | 10 (9+3+1) | 37/0 | 90 | Robert Jones |
| Muharemović (LEE) [pool] | v COV | 90/—/90 | 8 | 0/0 | 0.07 / — / 0.07 | — / 0.01 | 2 (0) | 0 | 17 (16+6+1) | 30/0 | 90 | Paul Tierney |
| Havertz (ARS) [pool] | v MCI | 90/—/90 | 8 | 1/0 | 0.61 / — / 0.61 | — / 0.01 | 3 (1) | 0 | 2 (2+0+0) | 30/2 | 90 | John Brooks |
| Evanilson (BOU) [pool] | @ FUL | 84/—/85 | 7 | 0/1 | 0.04 / — / 0.04 | — / 0.16 | 1 (0) | 2 | 2 (0+1+1) | 26/2 | 84' | Stuart Attwell |
| N.Jackson (AVL) [pool] | @ IPS | 82/—/83 | 2 | 0/0 | 0.31 / — / 0.31 | — / 0.02 | 3 (2) | 1 | 5 (1+3+1) | 16/0 | 82' | Michael Salisbury |
| Calvert-Lewin (LEE) [pool] | v COV | 76/—/77 | 7 | 1/0 | 0.49 / — / 0.49 | — / 0.31 | 2 (2) | 2 | 4 (1+3+0) | 43/1 | 76' | Paul Tierney |
| Wissa (NEW) [pool] | @ BHA | 23/—/23 | 0 | 0/0 | 0.00 / — / None | — / None | None (None) | 0 | 3 (0+1+2) | 1/0 | 23' | Simon Hooper |
| Kelleher (BRE) [pool] | @ MUN | 90/—/90 | 7 | 0/0 | 0.00 / — / None | — / None | None (None) | None | 0 (0+11+0) | 36/0 | 90 | Robert Jones |
| Tzolakis (HUL) [pool] | @ CRY | 90/—/90 | 1 | 0/0 | 0.00 / — / None | — / None | None (None) | 1 | 0 (4+14+0) | 10/0 | 90 | Jarred Gillett |
| Palmer (CHE) [pool] | @ NFO | 90/—/90 | 2 | 0/0 | 0.00 / — / None | — / 0.03 | None (None) | 1 | 6 (1+5+0) | 16/0 | 90 | Andy Madley |
| Wirtz (LIV) [pool] | @ EVE | 88/—/89 | 7 | 0/1 | 0.31 / — / 0.31 | — / 0.23 | 4 (2) | 4 | 9 (3+5+1) | 32/2 | 88' | Michael Oliver |
| Szoboszlai (LIV) [pool] | @ EVE | 90/—/90 | 10 | 1/0 | 0.07 / — / 0.06 | — / 0.21 | 1 (1) | 5 | 7 (2+4+1) | 42/3 | 90 | Michael Oliver |
| Cherki (MCI) [pool] | @ ARS | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Barnes (NEW) [pool] | @ BHA | 90/—/90 | 9 | 1/0 | 0.79 / — / 0.79 | — / 0.07 | 1 (1) | 0 | 4 (0+4+0) | 23/1 | 90 | Simon Hooper |
| Gibbs-White (NFO) [pool] | v CHE | 90/—/90 | 13 | 2/0 | 1.01 / — / 1.01 | — / 0.06 | 5 (2) | 1 | 4 (2+2+0) | 39/1 | 90 | Andy Madley |

## Consistency flags

- Minutes disagree: [('Barry', {'fpl': 90, 'understat': None, 'fotmob': 89}), ('Rudoni', {'fpl': 62, 'understat': None, 'fotmob': 63}), ('Evanilson', {'fpl': 84, 'understat': None, 'fotmob': 85}), ('N.Jackson', {'fpl': 82, 'understat': None, 'fotmob': 83}), ('Calvert-Lewin', {'fpl': 76, 'understat': None, 'fotmob': 77}), ('Wirtz', {'fpl': 88, 'understat': None, 'fotmob': 89})]
- xG models differ by >0.25: none
- FPL points vs FotMob fantasy points: all equal

## Team level

- NFO: Understat xG None goals None (A v None); FotMob ref Andy Madley; Expected goals (xG) ['1.36', '1.19']; Expected goals (xG) [None, None]; Expected goals (xG) ['1.36', '1.19']; xG open play ['0.52', '1.00']
- CHE: Understat xG None goals None (A v None); FotMob ref Andy Madley; Expected goals (xG) ['1.36', '1.19']; Expected goals (xG) [None, None]; Expected goals (xG) ['1.36', '1.19']; xG open play ['0.52', '1.00']
- LEE: Understat xG None goals None (A v None); FotMob ref Paul Tierney; Expected goals (xG) ['2.82', '0.58']; Expected goals (xG) [None, None]; Expected goals (xG) ['2.82', '0.58']; xG open play ['1.93', '0.28']
- COV: Understat xG None goals None (A v None); FotMob ref Paul Tierney; Expected goals (xG) ['2.82', '0.58']; Expected goals (xG) [None, None]; Expected goals (xG) ['2.82', '0.58']; xG open play ['1.93', '0.28']
- BRE: Understat xG None goals None (A v None); FotMob ref Robert Jones; Expected goals (xG) ['2.39', '2.43']; Expected goals (xG) [None, None]; Expected goals (xG) ['2.39', '2.43']; xG open play ['1.37', '1.71']
- AVL: Understat xG None goals None (A v None); FotMob ref Michael Salisbury; Expected goals (xG) ['0.83', '2.21']; Expected goals (xG) [None, None]; Expected goals (xG) ['0.83', '2.21']; xG open play ['0.63', '1.56']
- EVE: Understat xG None goals None (A v None); FotMob ref Michael Oliver; Expected goals (xG) ['0.71', '1.59']; Expected goals (xG) [None, None]; Expected goals (xG) ['0.71', '1.59']; xG open play ['0.34', '1.37']
- LIV: Understat xG None goals None (A v None); FotMob ref Michael Oliver; Expected goals (xG) ['0.71', '1.59']; Expected goals (xG) [None, None]; Expected goals (xG) ['0.71', '1.59']; xG open play ['0.34', '1.37']
- BHA: Understat xG None goals None (A v None); FotMob ref Simon Hooper; Expected goals (xG) ['1.73', '1.00']; Expected goals (xG) [None, None]; Expected goals (xG) ['1.73', '1.00']; xG open play ['1.45', '0.08']
- NEW: Understat xG None goals None (A v None); FotMob ref Simon Hooper; Expected goals (xG) ['1.73', '1.00']; Expected goals (xG) [None, None]; Expected goals (xG) ['1.73', '1.00']; xG open play ['1.45', '0.08']
- HUL: Understat xG None goals None (A v None); FotMob ref Jarred Gillett; Expected goals (xG) ['1.14', '1.28']; Expected goals (xG) [None, None]; Expected goals (xG) ['1.14', '1.28']; xG open play ['0.66', '1.05']
- BOU: Understat xG None goals None (A v None); FotMob ref Stuart Attwell; Expected goals (xG) ['1.60', '1.85']; Expected goals (xG) [None, None]; Expected goals (xG) ['1.60', '1.85']; xG open play ['0.31', '1.67']
- TOT: Understat xG None goals None (A v None); FotMob ref Peter Bankes; Expected goals (xG) ['0.71', '1.40']; Expected goals (xG) [None, None]; Expected goals (xG) ['0.71', '1.40']; xG open play ['0.44', '1.26']
- ARS: Understat xG None goals None (A v None); FotMob ref John Brooks; Expected goals (xG) ['1.95', '1.04']; Expected goals (xG) [None, None]; Expected goals (xG) ['1.95', '1.04']; xG open play ['1.79', '0.81']
- MCI: Understat xG None goals None (A v None); FotMob ref John Brooks; Expected goals (xG) ['1.95', '1.04']; Expected goals (xG) [None, None]; Expected goals (xG) ['1.95', '1.04']; xG open play ['1.79', '0.81']
- MUN: Understat xG None goals None (A v None); FotMob ref None; 
- IPS: Understat xG None goals None (A v None); FotMob ref None; 
- SUN: Understat xG None goals None (A v None); FotMob ref None; 
- FUL: Understat xG None goals None (A v None); FotMob ref None; 
- CRY: Understat xG None goals None (A v None); FotMob ref None; 

## Coverage C1–C19

| # | Status | Source | Note |
|---|---|---|---|
| C1 | OK | event/N/live minutes | official FPL minutes |
| C2 | PARTIAL | Understat (0/30) + FotMob/Opta (30/30) | SofaScore minutes are browser-only |
| C3 | OK | FotMob events (sub minute, injuredPlayerOut flag) | the REASON (tactical/game state) is a MID-cadence report item |
| C4 | OK | live minutes/starts + bootstrap status/news | why-absent text = FPL news; empty news → check reports |
| C5 | PARTIAL | derived across GWs | needs a per-club regular-starter baseline — not yet computed |
| C6 | OK | event/N/live total_points |  |
| C7 | OK | event/N/live |  |
| C8 | OK | event/N/live bonus + bps | final after data_checked |
| C9 | OK | event/N/live defensive_contribution, CBI, recoveries, tackles |  |
| C10 | OK | FPL saves; goals prevented needs xGOT faced (FotMob/SofaScore GK stats) | GK-only |
| C11 | PARTIAL | FPL own xG/xA/xGI + Understat + FotMob(Opta) | three models; FotMob and SofaScore share the Opta feed — count them as ONE provider |
| C12 | OK | FotMob total/on-target shots, big chances; Understat shots |  |
| C13 | PARTIAL | PitchAPI advanced/players (30/30 matched, 10/10 matches) — SCA, GCA, xT (possession value), progressive passes/carries, carries into box, take-ons, xG chain/build-up, xAG; team PPDA/field tilt | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; NULL = MISSING: xAG / xG chain / xG build-up empty for 5/10 matches (BHA v NEW, IPS v AVL, LEE v COV, NFO v CHE, MUN v BRE) — re-pulled automatically by later runs (late-field refresh); PL id resolved from /v1/leagues: l_4WFCIZ |
| C14 | OK | event/N/live cards |  |
| C15 | PARTIAL | Understat shot list (X, Y, xG, result, situation, body, last action) + FotMob shotmap (xGOT) |  |
| C16 | MISSING | SofaScore /event/{id}/player/{pid}/heatmap — browser only | not scriptable; attended POST step or device-bound task |
| C17 | OK | fixtures/?event=N (opponent, venue) | archetype comes from the team profile (F5) |
| C18 | OK | FotMob tackles/interceptions/clearances/blocks/aerials/recoveries |  |
| C19 | PARTIAL | FotMob accurate crosses, dribbles, passes into final third | through balls, progressive carries, offsides per player: SofaScore (browser) or FBref (blocked) |
