# POST snapshot — GW15 (generated 2026-12-16T01:55:13Z, live)

## ⛔ GATE: HOLD — 7 item(s)

| # | Param | Status | What is needed |
|---|---|---|---|
| 1 | C2 | MISSING | SofaScore minutes are browser-only |
| 2 | C11 | PARTIAL | three models; FotMob and SofaScore share the Opta feed — count them as ONE provider |
| 3 | C12 | MISSING | confirm |
| 4 | C13 | PARTIAL | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; NULL = MISSING: xAG / xG chain / xG build-up empty for 6/10 matches (SUN v NFO, ARS v BOU, LIV v LEE, BHA v EVE, IPS v NEW, FUL v BRE) — re-pulled automatically by later runs (late-field refresh); PL id resolved from /v1/leagues: l_4WFCIZ |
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
| Raya (ARS) | 95 | 0 | 0 | None | 0.0282 | None / None | 0 | 0 | 0 | 0 | 0/0 |
| Pedro Porro (TOT) | 96 | 8 | 0 | 0.231 | 0.1793 | 1.4824 / 1.1649 | 3 | 3 | 2 | 0 | 0/1 |
| Muñoz (NFO) | 95 | 4 | 0 | None | -0.006 | None / None | 3 | 0 | 0 | 0 | 0/0 |
| De Cuyper (BHA) | 95 | 5 | 1 | None | 0.0812 | None / None | 4 | 2 | 0 | 0 | 1/1 |
| Diop (IPS) | 45 | 0 | 0 | None | -0.1231 | None / None | 1 | 0 | 0 | 0 | 0/1 |
| Barnes (NEW) | 75 | 1 | 0 | None | -0.1258 | None / None | 2 | 0 | 6 | 4 | 1/2 |
| Yeremy (CRY) | 71 | 2 | 0 | 0.0392 | 0.0804 | 0.0628 / 0.0236 | 3 | 0 | 1 | 0 | 0/0 |
| Gibbs-White (NFO) | 95 | 2 | 0 | None | 0.1019 | None / None | 5 | 2 | 2 | 2 | 1/2 |
| B.Fernandes (MUN) | 96 | 16 | 0 | 0.7603 | 0.5649 | 2.6138 / 2.1262 | 10 | 6 | 2 | 0 | 1/2 |
| Haaland (MCI) | 101 | 1 | 0 | 0 | 0.774 | 2.1401 / 0.3462 | 0 | 0 | 0 | 0 | 1/3 |
| Mateta (CRY) | 96 | 0 | 0 | 0 | 1.1333 | 1.7641 / 0.1519 | 0 | 0 | 1 | 0 | 0/2 |
| Kinsky (TOT) | 96 | 0 | 0 | 0 | 0.0092 | 0.6592 / 0.6592 | 1 | 0 | 0 | 0 | 0/0 |
| Van Hecke (TOT) | 96 | 0 | 0 | 0 | 0.1015 | 1.387 / 1.3726 | 7 | 1 | 4 | 0 | 1/1 |
| Cunha (MUN) | 71 | 2 | 0 | 0.0392 | 0.0804 | 0.0628 / 0.0236 | 3 | 0 | 1 | 0 | 0/0 |
| Emegha (CHE) | 25 | 0 | 0 | 0 | -0.0011 | 0.1302 / 0.1302 | 0 | 0 | 0 | 0 | 0/1 |
| Calafiori (ARS) | 70 | 2 | 0 | None | -0.0528 | None / None | 0 | 0 | 1 | 0 | 0/0 |
| Ødegaard (ARS) | 95 | 4 | 1 | None | 1.0563 | None / None | 4 | 1 | 0 | 3 | 1/1 |
| Rogers (CHE) | 101 | 1 | 1 | 0 | 0.8957 | 1.2181 / 1.1461 | 1 | 1 | 1 | 0 | 0/4 |
| Hill (BOU) | 95 | 0 | 0 | None | 0.4698 | None / None | 2 | 0 | 0 | 0 | 0/0 |
| Evanilson (BOU) | 71 | 2 | 0 | None | -0.1901 | None / None | 0 | 0 | 1 | 0 | 0/0 |
| Kelleher (BRE) | 93 | 0 | 0 | None | 0.0852 | None / None | 0 | 0 | 0 | 0 | 0/0 |
| Lewis-Potter (BRE) | 75 | 2 | 1 | None | 0.8495 | None / None | 0 | 0 | 1 | 1 | 0/1 |
| Verbruggen (BHA) | 95 | 0 | 0 | None | 0.0135 | None / None | 0 | 0 | 0 | 0 | 0/0 |
| Groß (BHA) | 95 | 4 | 0 | None | 0.839 | None / None | 8 | 3 | 2 | 0 | 1/1 |
| Palmer (CHE) | 101 | 0 | 0 | 0 | 0.9018 | 0.4674 / 0.2022 | 2 | 1 | 2 | 1 | 1/4 |
| N.Jackson (AVL) | 93 | 2 | 1 | 0 | 1.6374 | 2.9634 / 1.8859 | 1 | 0 | 2 | 0 | 1/2 |
| Ajayi (HUL) | 96 | 0 | 0 | 0 | -0.0218 | 0.1355 / 0.1355 | 0 | 0 | 0 | 0 | 0/0 |
| Muharemović (LEE) | 93 | 0 | 0 | None | -0.149 | None / None | 7 | 0 | 0 | 0 | 1/2 |
| Calvert-Lewin (LEE) | 93 | 1 | 0 | None | -0.7279 | None / None | 1 | 0 | 0 | 0 | 1/1 |
| Wirtz (LIV) | 93 | 10 | 0 | None | 0.7647 | None / None | 10 | 7 | 1 | 0 | 1/3 |
| Szoboszlai (LIV) | 93 | 5 | 0 | None | -0.3608 | None / None | 4 | 3 | 1 | 0 | 0/2 |
| Cherki (MCI) | 20 | 1 | 0 | 0 | 0.0146 | 0.3938 / 0.3938 | 0 | 0 | 0 | 0 | 0/0 |
| Wissa (NEW) | 6 | 0 | 0 | None | -0.0212 | None / None | 0 | 0 | 0 | 0 | 0/0 |
| Tzolakis (HUL) | 96 | 0 | 0 | 0 | 0.0572 | 0.1905 / 0.1905 | 0 | 0 | 0 | 0 | 0/0 |
| Mendy (HUL) | 96 | 0 | 0 | 0 | 0.0096 | 0.1533 / 0.1533 | 0 | 0 | 0 | 0 | 0/0 |

Team (PitchAPI): IPS PPDA 19.76, field tilt 45.4, box entries 8, direct speed 2.28; NEW PPDA 8.86, field tilt 54.6, box entries 19, direct speed 2.73; LIV PPDA 10.16, field tilt 48.2, box entries 17, direct speed 2.9; LEE PPDA 9.63, field tilt 51.8, box entries 10, direct speed 2.78; FUL PPDA 14.83, field tilt 55.6, box entries 14, direct speed 2.5; BRE PPDA 10.44, field tilt 44.4, box entries 13, direct speed 2.64; MCI PPDA 6.79, field tilt 74.6, box entries 21, direct speed 1.11; CHE PPDA 14.08, field tilt 25.4, box entries 3, direct speed 1.67; ARS PPDA 10.39, field tilt 58, box entries 25, direct speed 1.92; BOU PPDA 13.7, field tilt 42, box entries 5, direct speed 1.93; SUN PPDA 16.83, field tilt 45, box entries 4, direct speed 2.68; NFO PPDA 8.06, field tilt 55, box entries 15, direct speed 2.58; BHA PPDA 9.22, field tilt 41.7, box entries 14, direct speed 2.63; EVE PPDA 10.06, field tilt 58.3, box entries 9, direct speed 2.3; COV PPDA 7.95, field tilt 57.2, box entries 10, direct speed 2.79; AVL PPDA 13.5, field tilt 42.8, box entries 9, direct speed 2.78; CRY PPDA 12.58, field tilt 24, box entries 4, direct speed 2.3; MUN PPDA 10.1, field tilt 76, box entries 20, direct speed 1.64; HUL PPDA 15.52, field tilt 17.6, box entries 4, direct speed 3.58; TOT PPDA 9.64, field tilt 82.4, box entries 22, direct speed 1.58

## Tracked players — per-match facts (owned first, then pool)

| Player | Opp | Min FPL/US/FM | Pts | G/A | xG FPL / US / Opta | xA US / Opta | Shots (SoT) | KP | DefCon (CBI+R+T) | BPS/Bonus | Sub | Ref |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Pedro Porro (TOT) | @ HUL | 90/—/— | 0 | 0/0 | 0.34 / — / — | — / — | — (—) | — | 3 (0+6+3) | 8/0 | 90 | — |
| Muñoz (NFO) | @ SUN | 90/—/— | 1 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 3 (1+3+2) | 1/0 | 90 | — |
| De Cuyper (BHA) | v EVE | 90/—/— | 2 | 0/0 | 0.23 / — / — | — / — | — (—) | — | 4 (2+1+2) | 11/0 | 90 | — |
| Diop (IPS) | v NEW | 45/—/— | -1 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 4 (4+2+0) | -11/0 | 45' | — |
| Van Hecke (TOT) | @ HUL | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Haaland (MCI) | v CHE | 90/—/— | 6 | 1/0 | 1.69 / — / — | — / — | — (—) | — | 3 (2+1+0) | 26/0 | 90 | — |
| Mateta (CRY) | v MUN | 90/—/— | 13 | 2/0 | 1.73 / — / — | — / — | — (—) | — | 5 (3+2+0) | 55/3 | 90 | — |
| Emegha (CHE) | @ MCI | 25/—/— | 1 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 3/0 | 25' | — |
| Raya (ARS) | v BOU | 90/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (1+6+0) | 8/0 | 90 | — |
| Kinsky (TOT) | @ HUL | 90/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+7+0) | 4/0 | 90 | — |
| Barnes (NEW) | @ IPS | 75/—/— | 3 | 0/0 | 0.02 / — / — | — / — | — (—) | — | 6 (0+6+0) | 9/0 | 75' | — |
| Yeremy (CRY) | v MUN | 85/—/— | 3 | 0/0 | 0.09 / — / — | — / — | — (—) | — | 12 (5+6+1) | 12/0 | 85' | — |
| Gibbs-White (NFO) | @ SUN | 90/—/— | 2 | 0/0 | 0.21 / — / — | — / — | — (—) | — | 10 (3+5+2) | 18/0 | 90 | — |
| B.Fernandes (MUN) | @ CRY | 90/—/— | 3 | 0/0 | 0.09 / — / — | — / — | — (—) | — | 8 (1+7+0) | 27/1 | 90 | — |
| Cunha (MUN) | @ CRY | 0/—/— | 0 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 0/0 | DNP | — |
| Calafiori (ARS) [pool] | v BOU | 70/—/— | 5 | 0/1 | 0.00 / — / — | — / — | — (—) | — | 5 (4+3+1) | 16/0 | 70' | — |
| Hill (BOU) [pool] | @ ARS | 90/—/— | 8 | 1/0 | 0.58 / — / — | — / — | — (—) | — | 14 (9+1+5) | 15/0 | 90 | — |
| Ajayi (HUL) [pool] | v TOT | 90/—/— | 9 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 11 (8+3+3) | 26/1 | 90 | — |
| Muharemović (LEE) [pool] | @ LIV | 90/—/— | 8 | 0/0 | 0.31 / — / — | — / — | — (—) | — | 11 (11+4+0) | 24/0 | 90 | — |
| Mendy (HUL) [pool] | v TOT | 90/—/— | 8 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 18 (17+2+1) | 22/0 | 90 | — |
| Evanilson (BOU) [pool] | @ ARS | 71/—/— | 2 | 0/0 | 0.12 / — / — | — / — | — (—) | — | 3 (0+3+0) | 10/0 | 71' | — |
| N.Jackson (AVL) [pool] | @ COV | 90/—/— | 20 | 3/1 | 2.24 / — / — | — / — | — (—) | — | 1 (0+1+0) | 94/3 | 90 | — |
| Calvert-Lewin (LEE) [pool] | @ LIV | 90/—/— | 2 | 0/0 | 0.54 / — / — | — / — | — (—) | — | 3 (2+1+0) | 7/0 | 90 | — |
| Wissa (NEW) [pool] | @ IPS | 2/—/— | 1 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 3/0 | 2' | — |
| Kelleher (BRE) [pool] | @ FUL | 90/—/— | 11 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (2+15+0) | 42/3 | 90 | — |
| Verbruggen (BHA) [pool] | v EVE | 90/—/— | 2 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (1+5+0) | 6/0 | 90 | — |
| Tzolakis (HUL) [pool] | v TOT | 90/—/— | 10 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (4+15+0) | 38/3 | 90 | — |
| Ødegaard (ARS) [pool] | v BOU | 90/—/— | 15 | 2/0 | 1.06 / — / — | — / — | — (—) | — | 6 (0+4+2) | 61/3 | 90 | — |
| Rogers (CHE) [pool] | @ MCI | 90/—/— | 10 | 1/0 | 0.13 / — / — | — / — | — (—) | — | 10 (4+5+1) | 32/3 | 90 | — |
| Lewis-Potter (BRE) [pool] | @ FUL | 75/—/— | 9 | 1/0 | 0.15 / — / — | — / — | — (—) | — | 8 (5+3+0) | 31/1 | 75' | — |
| Groß (BHA) [pool] | v EVE | 90/—/— | 10 | 1/0 | 0.81 / — / — | — / — | — (—) | — | 6 (4+1+1) | 38/3 | 90 | — |
| Palmer (CHE) [pool] | @ MCI | 90/—/— | 7 | 1/0 | 0.25 / — / — | — / — | — (—) | — | 5 (2+2+1) | 29/0 | 90 | — |
| Wirtz (LIV) [pool] | v LEE | 90/—/— | 3 | 0/0 | 0.45 / — / — | — / — | — (—) | — | 9 (3+6+0) | 29/0 | 90 | — |
| Szoboszlai (LIV) [pool] | v LEE | 90/—/— | 3 | 0/0 | 0.53 / — / — | — / — | — (—) | — | 7 (1+5+1) | 12/0 | 90 | — |
| Cherki (MCI) [pool] | v CHE | 8/—/— | 1 | 0/0 | 0.00 / — / — | — / — | — (—) | — | 0 (0+0+0) | 4/0 | 8' | — |

## Consistency flags

- Minutes disagree: none
- xG models differ by >0.25: none
- FPL points vs FotMob fantasy points: all equal

## Team level

- IPS: Understat xG None goals None (A v None); FotMob ref None; 
- NEW: Understat xG None goals None (A v None); FotMob ref None; 
- LIV: Understat xG None goals None (A v None); FotMob ref None; 
- LEE: Understat xG None goals None (A v None); FotMob ref None; 
- FUL: Understat xG None goals None (A v None); FotMob ref None; 
- BRE: Understat xG None goals None (A v None); FotMob ref None; 
- MCI: Understat xG None goals None (A v None); FotMob ref None; 
- CHE: Understat xG None goals None (A v None); FotMob ref None; 
- ARS: Understat xG None goals None (A v None); FotMob ref None; 
- BOU: Understat xG None goals None (A v None); FotMob ref None; 
- SUN: Understat xG None goals None (A v None); FotMob ref None; 
- NFO: Understat xG None goals None (A v None); FotMob ref None; 
- BHA: Understat xG None goals None (A v None); FotMob ref None; 
- EVE: Understat xG None goals None (A v None); FotMob ref None; 
- COV: Understat xG None goals None (A v None); FotMob ref None; 
- AVL: Understat xG None goals None (A v None); FotMob ref None; 
- CRY: Understat xG None goals None (A v None); FotMob ref None; 
- MUN: Understat xG None goals None (A v None); FotMob ref None; 
- HUL: Understat xG None goals None (A v None); FotMob ref None; 
- TOT: Understat xG None goals None (A v None); FotMob ref None; 

## Coverage C1–C19

| # | Status | Source | Note |
|---|---|---|---|
| C1 | OK | event/N/live minutes | official FPL minutes |
| C2 | MISSING | Understat (0/33) + FotMob/Opta (0/33) | SofaScore minutes are browser-only |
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
| C13 | PARTIAL | PitchAPI advanced/players (33/33 matched, 10/10 matches) — SCA, GCA, xT (possession value), progressive passes/carries, carries into box, take-ons, xG chain/build-up, xAG; team PPDA/field tilt | free key in secret PITCHAPI_KEY; zone-14 and deep completions not provided; NULL = MISSING: xAG / xG chain / xG build-up empty for 6/10 matches (SUN v NFO, ARS v BOU, LIV v LEE, BHA v EVE, IPS v NEW, FUL v BRE) — re-pulled automatically by later runs (late-field refresh); PL id resolved from /v1/leagues: l_4WFCIZ |
| C14 | OK | event/N/live cards |  |
| C15 | MISSING | Understat shot list (X, Y, xG, result, situation, body, last action) + FotMob shotmap (xGOT) |  |
| C16 | MISSING | SofaScore /event/{id}/player/{pid}/heatmap — browser only | not scriptable; attended POST step or device-bound task |
| C17 | OK | fixtures/?event=N (opponent, venue) | archetype comes from the team profile (F5) |
| C18 | MISSING | FotMob tackles/interceptions/clearances/blocks/aerials/recoveries |  |
| C19 | MISSING | FotMob accurate crosses, dribbles, passes into final third | through balls, progressive carries, offsides per player: SofaScore (browser) or FBref (blocked) |
