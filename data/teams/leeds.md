# Leeds United — data doc
*Feeder-written (2026-12-29 07:35 UTC); do not edit. Narrative: `profiles/teams/leeds.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-29 07:35 UTC)
**Manager:** Daniel Farke · **Venue:** Elland Road · **SofaScore:** https://www.sofascore.com/football/team/leeds-united/34 · **FPL code:** LEE
**Table:** 6th, 27 pts (7W 6D 4L, GF 22 GA 14) · Home 4th (5-3-0, 15:4) · Away 11th (2-3-4, 7:10)
**Standing context (F15):** 21 league games left · points v 4th -3, v 5th -1, v 17th (last safe) +13, v 18th +14 · goal difference +8
**Suspension watch (D7, all players of the club):** Bogle — ⚠ 5/5 yellows — at the threshold, check the ban was served; Ampadu — ⚠ 5/5 yellows — at the threshold, check the ban was served; Longstaff — 🟨 **ONE FROM A BAN** (4/5 before GW19); Calvert-Lewin — 🟨 2 from a ban (3/5) [FPL]
**Goal timing & game state (F17, 17 league matches):** goals after 75′ — for 8/22 (36%), against 2/14 (14%) · scored first 8, conceded first 6 (35% of matches), goalless 3 · points from losing positions 5 of 21 (7 matches behind at some point) · points from winning positions 22 of 27 (9 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Muharemović (DEF) 10.4/90, hit 10/17; Ampadu (MID) 11.2/90, hit 7/16; Elvedi (DEF) 9.2/90, hit 7/15; Justin (DEF) 7.2/90, hit 4/17; Stach (MID) 10.3/90, hit 3/14; Bijol (DEF) 13.6/90, hit 2/6
**Manager tenure (F13, SofaScore):** Daniel Farke since 04 Jul 2023 · 167 matches in charge, all competitions (84W 44D 39L) · 17 league matches this season · contract to 30 Jun 2027 · previous club Borussia M'gladbach · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Manchester United — last 4: Oct 2026 Premier League Leeds United 1–1 Manchester United (yellows 2–2, xG 1.41–0.92); Apr 2026 Premier League Manchester United 1–2 Leeds United (yellows 3–2, reds 1–0, xG 1.27–2.57); Jan 2026 Premier League Leeds United 1–1 Manchester United (yellows 0–1, xG 0.90–1.59); Feb 2023 Premier League Leeds United 0–2 Manchester United (yellows 2–1, xG 1.81–1.12) · 13 yellows in 4 | v Nottingham Forest — last 4: Aug 2026 EFL Cup Nottingham Forest 0–2 Leeds United (yellows 4–3, xG 1.21–2.58); Aug 2026 Premier League Nottingham Forest 0–1 Leeds United (yellows 2–1, xG 0.66–0.47); Feb 2026 Premier League Leeds United 3–1 Nottingham Forest (yellows 1–1, xG 2.83–1.33); Nov 2025 Premier League Nottingham Forest 3–1 Leeds United (yellows 2–1, xG 2.55–0.74) · 15 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 51.0%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 1.5/match (line height), fast breaks 0.9/match (season), both sides' xG 2.79/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 13 (permanent 5, loan 2, free 0, loan returns 6) · out 14 · flags: Joël Piroe: still in an FPL set-piece order — use #2 or observation — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 17 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 26.25 | 10 | Big chances against | 32 | 3 |
| xGOT | 22.66 | 10 | Box shots against | 128 | 4 |
| xA | 12.68 | 15 | Corners against | 69 | 3 |
| Shots | 218 | 13 | Crosses faced | 285 | 10 |
| SoT | 67 | 12 | Dribbled past | 118 | 7 |
| Big chances | 50 | 5 | Errors→shot | 8 | 2 |
| Shots in box | 142 | 14 | GK goals prevented | 4.30 | 2 |
| Corners | 75 | 13 | Clearances | 481 | 6 |
| Crosses | 343 | 5 | Tackles | 298 | 5 |
| Fast breaks | 16 | 15 | Interceptions | 162 | 7 |
| FK shots | 8 | 6 | Def. contributions | 1005 | 4 |
| Possession % | 48.29 | 12 | Aerial % | 50.84 | 9 |
| Pass % | 80.07 | 12 | Duel % | 51.72 | 5 |
| Long balls | 565 | 9 | Fouls | 213 | 14 |
| Dribbles | 116 | 9 | Yellows | 31 | 5 |
| Shots against | 213 | 8 | Km covered | 2024 | 2 |
| SoT against | 68 | 8 | Sprints | 1973 | 7 |
Per match: xG 1.54 · xGOT 1.33 · shots 12.8 · shots against 12.5 · big chances 2.9 for / 1.9 against · corners 4.4 / 4.1 · crosses 20.2 / 16.8 · possession 48.3%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12 | H | Coventry City | 3–0 | 2.82/— | 0.58/— | 54 | 22/8 | 6/3 | 16/4 | 6/4 | 6/1 | 9/3 | 22/5 v 15/1 | 1/1 |
| 13 | A | Manchester City | 0–2 | 0.49/— | 1.03/— | 49 | 9/11 | 1/3 | 5/9 | 3/4 | 1/2 | 5/5 | 23/2 v 7/1 | 0/1 |
| 14 | H | Ipswich Town | 2–1 | 1.14/— | 0.44/— | 58 | 10/6 | 3/1 | 7/5 | 3/1 | 4/2 | 3/2 | 15/4 v 10/2 | 1/1 |
| 15 | A | Liverpool FC | 0–0 | 1.16/— | 2.40/— | 48 | 12/18 | 1/7 | 6/15 | 2/5 | 2/6 | 3/9 | 18/3 v 20/5 | 2/7 |
| 16 | H | Fulham | 3–0 | 3.93/— | 0.32/— | 55 | 15/5 | 7/2 | 11/4 | 4/2 | 7/0 | 5/1 | 25/2 v 12/1 | 4/3 |
| 17 | A | Aston Villa | 0–2 | 0.76/— | 1.66/— | 42 | 9/19 | 4/6 | 6/10 | 1/7 | 2/1 | 5/5 | 20/1 v 15/2 | 1/2 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12 | H | Coventry City | 3–0 | 3-4-2-1 | 12/11 | 1/1 | 0/0 | 460/400 | 46/72 | Joseph (Knee Injury) | Amenda (Calf Injury), Eccles (Knock Injury), Woolfenden (Knee Injury), Awoniyi (Ankle Injury), Yirenkyi (Knock Injury; doubtful) | Paul Tierney |
| 13 | A | Manchester City | 0–2 | 3-4-2-1 | 13/9 | 0/0 | 0/0 | 471/512 | 55/48 | Bogle (ban (yellows)), Joseph (Knee Injury), Gudmundsson (Back Injury; doubtful) | — | Chris Kavanagh |
| 14 | H | Ipswich Town | 2–1 | 3-4-2-1 | 14/12 | 2/3 | 0/0 | 564/414 | 76/63 | James (Hamstring Injury), Joseph (Knee Injury) | Palacios (Hamstring Injury), Furlong (Knee Injury; doubtful) | Josh Smith |
| 15 | A | Liverpool FC | 0–0 | 3-4-2-1 | 8/17 | 1/2 | 0/0 | 421/446 | 65/53 | Aaronson (Foot Injury), Joseph (Knee Injury), Okafor (Calf Injury) | Barcola (ban (cards)), Allister (ban (yellows)), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury), Dijk (Physical Discomfort; doubtful) | Stuart Attwell |
| 16 | H | Fulham | 3–0 | 3-4-2-1 | 8/11 | 3/3 | 0/1 | 532/449 | 73/37 | Aaronson (Foot Injury), Joseph (Knee Injury), Okafor (Calf Injury) | Lecomte (Achilles Tendon Injury), King (Ankle Injury), Bobb (Groin Injury), Sessegnon (Hamstring Injury), Larsson (Muscle Injury; doubtful) | Peter Bankes |
| 17 | A | Aston Villa | 0–2 | 3-4-2-1 | 13/9 | 2/3 | 0/0 | 406/574 | 47/75 | Ampadu (ban (yellows)), Stach (Knock Injury), Aaronson (Foot Injury), Gudmundsson (Muscle Injury), Joseph (Knee Injury) | Gomes (ban (cards)), Onana (Cruciate Ligament Injury), Goretzka (Hamstring Injury), Lindelöf (Hamstring Injury) | Robert Jones |
Per match: fouls 12.5 / 11.5 · yellows 1.82 / 2.12 · reds 0 / 1 (season) · offsides forced 2.2, committed 2.5 · crosses attempted 20.2 / faced 16.8. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (8): xG 2.01 for / 0.82 against per match · Away (9): xG 1.14 / 1.45. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW17 A v Aston Villa 0–2 (Sat 26 Dec 12:30 UTC) — formation 3-4-2-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| James Trafford | G | 90 | 6.8 | 0.00 | 0.00 | 0 | 0 | 2 | 0 | 42 |
| James Justin | D | 90 | 6.6 | 0.00 | 0.13 | 1 | 0 | 5 | 1 | 52 |
| Nico Elvedi | D | 90 | 7 | 0.00 | 0.00 | 0 | 0 | 13 | 0 | 67 |
| Tarik Muharemović | D | 90 | 6.5 | 0.02 | 0.01 | 0 | 1 | 6 | 0 | 86 |
| Jayden Bogle | M | 90 | 7.7 | 0.14 | 0.07 | 1 | 3 | 12 | 3 | 56 |
| Ilia Gruev | M | 62 | 6.1 | 0.00 | 0.01 | 0 | 0 | 1 | 0 | 29 |
| Ao Tanaka | M | 90 | 7 | 0.00 | 0.01 | 1 | 0 | 6 | 2 | 64 |
| Melvin Bard | M | 62 | 6.2 | 0.00 | 0.01 | 0 | 0 | 3 | 2 | 40 |
| Sean Longstaff | F | 90 | 6.8 | 0.00 | 0.01 | 1 | 0 | 5 | 5 | 66 |
| Harry Wilson | F | 74 | 7 | 0.17 | 0.00 | 0 | 2 | 3 | 3 | 30 |
| Dominic Calvert-Lewin | F | 90 | 6.5 | 0.06 | 0.02 | 1 | 1 | 1 | 0 | 25 |
Subs used: Daniel James (28'), Noah Okafor (28'), Lukas Nmecha (16')
Goals: 16' Nicolas Jackson (assist Johan Manzambi) [opp]; 28' Ilia Gruev [opp, ownGoal]
Substitutions (own): 62' Daniel James for Melvin Bard; 62' Noah Okafor for Ilia Gruev; 74' Lukas Nmecha for Harry Wilson
Cards: 23' Melvin Bard (yellow, own); 31' Matty Cash (yellow, opp); 59' Boubacar Kamara (yellow, opp); 75' Ross Barkley (yellow, opp); 78' Noah Okafor (yellow, own)
**Baseline XI change vs GW16 (3-4-2-1 → 3-4-2-1):** in — Ilia Gruev, Melvin Bard; out — Ethan Ampadu, Gabriel Gudmundsson.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 12 | H Coventry City | 40' | FOR | Dominic Calvert-Lewin | Sean Longstaff | [no Understat] | — |
| 12 | H Coventry City | 45' | FOR | Sean Longstaff | Ethan Ampadu | [no Understat] | — |
| 12 | H Coventry City | 66' | FOR | Sean Longstaff | Gabriel Gudmundsson | [no Understat] | — |
| 13 | A Manchester City | 28' | AGAINST | Enzo Fernández | Jérémy Doku | [no Understat] | — |
| 13 | A Manchester City | 40' | AGAINST | Erling Haaland | Iliman Ndiaye | [no Understat] | — |
| 14 | H Ipswich Town | 4' | FOR | Dominic Calvert-Lewin | Nico Elvedi | [no Understat] | — |
| 14 | H Ipswich Town | 68' | AGAINST | Florentino Luís | Jack Clarke | [no Understat] | — |
| 14 | H Ipswich Town | 90' | FOR | Dominic Calvert-Lewin | Lukas Nmecha | [no Understat] | — |
| 16 | H Fulham | 78' | FOR | Dominic Calvert-Lewin | — | [no Understat] | — |
| 16 | H Fulham | 86' | FOR | Daniel James | Harry Wilson | [no Understat] | — |
| 16 | H Fulham | 90' | FOR | Dominic Calvert-Lewin | Daniel James | [no Understat] | — |
| 17 | A Aston Villa | 16' | AGAINST | Nicolas Jackson | Johan Manzambi | [no Understat] | — |
| 17 | A Aston Villa | 28' | AGAINST | Ilia Gruev | — | own goal | — |
Scored 22: [no Understat] 12, open play 5, corner 2, direct FK 1, own goal 1, penalty 1 · Conceded 14: [no Understat] 7, open play 5, corner 1, own goal 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW16 FOR v Fulham 78' Dominic Calvert-Lewin [PEN MISSED]: — no commentary line — · before: 74' Penalty conceded by Kenny Tete (Fulham) with a handball in the penalty area. ‹ 74' VAR Decision: Penalty Leeds United. ‹ 73' Attempt saved. Jayden Bogle (Leeds United) header from very close range is saved in the cen
- GW16 FOR v Fulham 78' Dominic Calvert-Lewin: — no commentary line —
- GW16 FOR v Fulham 86' Daniel James (assist Harry Wilson): — no commentary line — · before: 84' Calvin Bassey (Fulham) wins a free kick in the defensive half. ‹ 84' Foul by Harry Wilson (Leeds United). ‹ 83' Macaulay Zepa (Fulham) wins a free kick in the defensive half.
- GW16 FOR v Fulham 90+2' Dominic Calvert-Lewin (assist Daniel James): — no commentary line — · before: 90+1' Attempt saved. Macaulay Zepa (Fulham) left footed shot from the right side of the box is  ‹ 90' Shea Charles (Fulham) wins a free kick in the attacking half. ‹ 90' Foul by Sean Longstaff (Leeds United).
- GW17 AG v Aston Villa 16' Nicolas Jackson (assist Johan Manzambi): — no commentary line — · before: 10' Attempt missed. Matty Cash (Aston Villa) right footed shot from the centre of the box misse ‹ 4' Foul by Tarik Muharemovic (Leeds United). ‹ 4' John McGinn (Aston Villa) wins a free kick in the defensive half.
- GW17 FOR v Aston Villa 28' Ilia Gruev [OG]: — no commentary line —

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW13 A v Manchester City 28' Enzo Fernández: no structured culprit — reports only
- GW13 A v Manchester City 40' Erling Haaland: no structured culprit — reports only
  · GW13 other flags: Joe Rodon lastManTackle 1; Ethan Ampadu errorLeadToAShot 1
- GW14 H v Ipswich Town 68' Florentino Luís: no structured culprit — reports only
  · GW14 other flags: Tarik Muharemović errorLeadToAShot 1
- GW17 A v Aston Villa 16' Nicolas Jackson: no structured culprit — reports only
- GW17 A v Aston Villa 28' Ilia Gruev [OG]: Ilia Gruev own goal [CONFIRMED — SofaScore]
  · GW17 other flags: Melvin Bard errorLeadToAShot 1

### xG by situation (E5, Understat, 8 matches: GW1, 2, 3, 4, 5, 6, 7, 8)
| Situation | Shots for | xG for | Goals for | Shots against | xG against | Goals against |
|---|---|---|---|---|---|---|
| open play | 71 | 8.03 | 5 | 87 | 8.42 | 5 |
| corner | 15 | 3.09 | 2 | 15 | 1.39 | 1 |
| set piece | 5 | 0.45 | 0 | 10 | 0.98 | 0 |
| direct FK | 4 | 0.19 | 1 | 3 | 0.23 | 0 |
Totals per match: xG 1.47 (npxG 1.47) for, xGA 1.38 (np 1.38) against · dead-ball share of xG 32% for, 24% against · penalties won 0, conceded 0 (E9; includes missed).

**Corner shot zones (E6, Understat; lane from the attacking team's view, side of delivery not published):** for — 15 shots, xG 3.09, 2 goals, headed 5: 6-yard box, central 2 shots, xG 1.51, 1 goals; penalty area, central 7 shots, xG 1.36, 1 goals; penalty area, right 3 shots, xG 0.15, 0 goals · against — 15 shots conceded, xG 1.39, 1 goals, headed 8: penalty area, central 8 shots, xG 0.75, 0 goals; 6-yard box, central 3 shots, xG 0.50, 1 goals; penalty area, right 2 shots, xG 0.09, 0 goals. Delivery type (in/out-swinging) and first-contact winner are video items — see the narrative Set pieces block.

**Set-piece defending (F10, 8 league matches):** corners faced 33 · corner shots conceded 15 (headed 8), xG 1.39, goals 1 · xG per corner faced 0.042 (rank 14 of 20, 1 = weakest) · weak zone: penalty-spot band (0.83 xG, 60% of theirs v 26% league) · signal: **neutral** [DERIVED] · scheme: **ZONAL** — beaten by an out-swinger to the six-yard channel `[CONFIRMED]` (claude/set-piece-takers.md)

**Corners (E10 data layer):** observed takers GW1–17 [CONFIRMED — LiveScore Block L, 39 corners; side L/R as LiveScore records it; foot from SofaScore]: Anton Stach 26 (17L/9R, both foot); Harry Wilson 6 (1L/5R, left foot); Sean Longstaff 6 (6L/0R, right foot); Daniel James 1 (1L/0R, 1 short, right foot). First contact on corners that ended in a shot (Understat) — for: Tarik Muharemovic 3 (3 headed), Jayden Bogle 3 — 1 goal, Dominic Calvert-Lewin 2 (1 headed) — 1 goal, Ao Tanaka 2, Noah Okafor 2 · against (who beat them): Nathan Collins 2 (2 headed), Luke O&#039;Nien 2 (1 headed), Nikola Milenkovic 1 (1 headed), Igor Jesus 1 (1 headed), Thiago 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 39.5 (rank 14 of 20, 1 = highest line) · block length 21.4 (rank 11, 1 = most compact) · width 66.1. Per match: GW12 H v Coventry City 3-4-2-1: back line 38, front 62, length 24, width 65 (54% poss); GW13 A v Manchester City 3-4-2-1: back line 44, front 59, length 15, width 64 (49% poss); GW14 H v Ipswich Town 3-4-2-1: back line 39, front 64, length 25, width 72 (58% poss); GW15 A v Liverpool FC 3-4-2-1: back line 41, front 62, length 21, width 64 (48% poss); GW16 H v Fulham 3-4-2-1: back line 45, front 65, length 20, width 62 (55% poss); GW17 A v Aston Villa 3-4-2-1: back line 40, front 53, length 13, width 58 (42% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 0.79/match and 2.3 pts/match v 1.71 and 1.4 against the rest → **struggles — chance creation drops** (threshold: xG v LB at least 90% of the rest). GW1 A v Nottingham Forest 1–0, xG 0.47, box shots 6, poss 44%; GW8 A v Sunderland 0–0, xG 0.76, box shots 7, poss 50%; GW14 H v Ipswich Town 2–1, xG 1.14, box shots 7, poss 58%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Stach 5, Elvedi 1, Tanaka 1** · FPL editorial order: Longstaff #1, Stach #2, Wilson #3
- Direct free-kick shooters: **Stach 4** · FPL order: Stach #1, Wilson #2, Longstaff #3
- Penalties taken: **—** · FPL order: Calvert-Lewin #1, Nmecha #2, Piroe #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Stach 2, Wilson 1**
- Corner targets (headed shots from corners): **Muharemovic 3, Calvert-Lewin 1, Justin 1** · corner shots 15
- **DISAGREEMENT:** observed corner taker Anton Stach (5) v FPL #1 Longstaff — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Daniel James 1 (0.41/90, percentile 86, 218 min) · club total 15 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 374 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 6.83, field tilt 43.6, possession 44.2%, box entries 5, direct speed 2.49, SCA 20; GW2: PPDA 11.73, field tilt 41.1, possession 47.1%, box entries 7, direct speed 2.56, SCA 24; GW3: PPDA 11.61, field tilt 33.9, possession 33.7%, box entries 7, direct speed 2.89, SCA 18; GW4: PPDA 11.54, field tilt 46.8, possession 50.6%, box entries 14, direct speed 2.29, SCA 28; GW5: PPDA 9, field tilt 40.1, possession 50.9%, box entries 6, direct speed 2.29, SCA 21; GW6: PPDA 10.03, field tilt 29.2, possession 41.8%, box entries 6, direct speed 2.72, SCA 18; GW7: PPDA 7.91, field tilt 59.9, possession 61.1%, box entries 7, direct speed 2.15, SCA 24; GW8: PPDA 8.33, field tilt 50.2, possession 49.3%, box entries 8, direct speed 2.43, SCA 20; GW9: PPDA 9.67, field tilt 55.8, possession 56.4%, box entries 9, direct speed 2.29, SCA 18; GW10: PPDA 9.55, field tilt 40, possession 39.4%, box entries 10, direct speed 3.05, SCA 30; GW11: PPDA 11.18, field tilt 50.9, possession 43.8%, box entries 14, direct speed 2.32, SCA 42; GW12: PPDA 8.92, field tilt 58.8, possession 53.3%, box entries 14, direct speed 2.29, SCA 44; GW13: PPDA 7.06, field tilt 42.6, possession 48.4%, box entries 7, direct speed 1.91, SCA 18; GW14: PPDA 8.74, field tilt 55.1, possession 57.6%, box entries 10, direct speed 2.23, SCA 19; GW15: PPDA 9.63, field tilt 51.8, possession 48.6%, box entries 10, direct speed 2.78, SCA 20; GW16: PPDA 10.76, field tilt 62.5, possession 53.9%, box entries 8, direct speed 1.66, SCA 30; GW17: PPDA 14.25, field tilt 37.9, possession 41.6%, box entries 7, direct speed 2.18, SCA 17

**Zone 14 (C13, SofaScore heat-map points, 17 league matches):** for 28.2/match (rank 12 of 20) · conceded 30.1/match (rank 9 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 3.9/match · allowed 5.8/match · PPDA 9.0. Per match for/allowed: GW3 8/6; GW4 9/5; GW5 0/4; GW6 1/11; GW7 5/4; GW8 5/5 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 3-4-2-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: James Trafford (16, 3/3)
- DEF: James Justin (16, 3/3), Tarik Muharemović (16, 3/3), Nico Elvedi (15, 3/3)
- MID: Ao Tanaka (16, 3/3), Jayden Bogle (15, 3/3), Sean Longstaff (14, 3/3), Ethan Ampadu (13, 2/3), Ilia Gruev (3, 1/3)
- FWD: Dominic Calvert-Lewin (16, 3/3)
- Contested slots: none · Excluded (FPL flag): Gabriel Gudmundsson — Groin injury - 50% chance of playing
- Absent last match (E12, SofaScore list): Ampadu (ban (yellows)), Stach (Knock Injury), Aaronson (Foot Injury), Gudmundsson (Muscle Injury), Joseph (Knee Injury)
- Substitutions this season (C3): GW14 64' Sean Longstaff→Anton Stach TACTICAL; GW14 46' Noah Okafor→Brenden Aaronson HALF-TIME; GW15 80' Ao Tanaka→Ilia Gruev TACTICAL; GW15 78' Harry Wilson→Lukas Nmecha TACTICAL; GW16 90' Dominic Calvert-Lewin→Jean-Mattéo Bahoya LATE; GW16 88' Harry Wilson→Lukas Nmecha LATE; GW16 62' Ao Tanaka→Anton Stach TACTICAL; GW16 62' James Justin→Daniel James TACTICAL; GW16 62' Gabriel Gudmundsson→Melvin Bard TACTICAL; GW17 74' Harry Wilson→Lukas Nmecha CHASING; GW17 62' Melvin Bard→Daniel James CARD-RISK; GW17 62' Ilia Gruev→Noah Okafor CHASING

### First-choice players and absences (F14) — generated 2026-12-29 07:35 UTC
First choice = starter baseline (GK, 3 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | James Trafford | start weight 16 | OK | a | — | — |
| CB | Tarik Muharemović | start weight 16 | OK | a | Jaka Bijol | — |
| CB | Nico Elvedi | start weight 15 | OK | a 100% | Jaka Bijol | — |
| CB | Joe Rodon | start weight 1 | OK | a 100% | Jaka Bijol | — |
| xGI #1 | Dominic Calvert-Lewin | xGI 10.98 | OK | a 100% | Noah Okafor | — |
| xGI #2 | Jayden Bogle | xGI 4.35 | OK | a 100% | Noah Okafor | — |
| Penalties #1 (FPL) | Calvert-Lewin | FPL order | OK | a 100% | Nmecha | — |
| Direct FK #1 (FPL) | Stach | FPL order | DOUBT | d 50% — Knock - 50% chance of playing | Wilson | — |
| Corners (observed) | Anton Stach | 26 corners taken | DOUBT | d 50% — Knock - 50% chance of playing | Harry Wilson | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 A Nottingham Forest: Nico Elvedi (did not start) · GW2 H Brentford: Nico Elvedi (did not start) · GW3 A Brighton & Hove Albion: Joe Rodon (Hamstring Injury) · GW4 H Newcastle United: Joe Rodon (Hamstring Injury) · GW5 H Crystal Palace: Joe Rodon (Hamstring Injury) · GW6 A Arsenal: Joe Rodon (Hamstring Injury) · GW7 H Manchester United: Joe Rodon (Hamstring Injury) · GW8 A Sunderland: Nico Elvedi (did not start), Joe Rodon (Hamstring Injury) · GW9 A Bournemouth: Joe Rodon (did not start) · GW10 H Tottenham Hotspur: Joe Rodon (did not start) · GW11 A Chelsea: Joe Rodon (did not start) · GW12 H Coventry City: Joe Rodon (did not start) · GW13 A Manchester City: Jayden Bogle (ban (yellows)) · GW14 H Ipswich Town: Joe Rodon (did not start) · GW15 A Liverpool FC: Joe Rodon (did not start) · GW16 H Fulham: Joe Rodon (did not start) · GW17 A Aston Villa: Joe Rodon (did not start)

### Next fixtures (all competitions)
- Tue 29 Dec 19:30 UTC · Premier League R18 · A v Hull City
- Fri 01 Jan 20:00 UTC · Premier League R19 · H v Everton
- Wed 06 Jan 20:15 UTC · Premier League R20 · H v Manchester City
- Sat 09 Jan 17:45 UTC · FA Cup R3 · H v Crystal Palace
- Sun 17 Jan 16:30 UTC · Premier League R21 · A v Tottenham Hotspur
- Mon 25 Jan 20:00 UTC · Premier League R22 · H v Chelsea

### FPL availability flags (players with league minutes this season)
Gudmundsson — Groin injury - 50% chance of playing (50%); Stach — Knock - 50% chance of playing (50%); Aaronson — Foot injury - Unknown return date (0%)
<!-- AUTO:END -->
### Match-log facts (FX-09, one line per league match)
- GW1 A Nottingham Forest 1–0 · xG 0.47–0.66 · poss 44% · 3-4-2-1 · scorers: Anton Stach 88'
- GW2 H Brentford 1–1 · xG 1.46–1.67 · poss 47% · 3-4-2-1 · scorers: Dominic Calvert-Lewin 79'
- GW3 A Brighton & Hove Albion 1–1 · xG 2.49–2.19 · poss 33% · 3-5-2 · scorers: Jayden Bogle 15'
- GW4 H Newcastle United 4–1 · xG 2.08–0.88 · poss 50% · 3-5-2 · scorers: Lewis Miley 32', Jayden Bogle 34', Dominic Calvert-Lewin 45', Noah Okafor 59'
- GW5 H Crystal Palace 0–0 · xG 1.31–1.06 · poss 51% · 3-4-2-1 · scorers: none
- GW6 A Arsenal 1–2 · xG 0.62–2.33 · poss 42% · 3-4-2-1 · scorers: James Justin 55'
- GW7 H Manchester United 1–1 · xG 1.41–0.92 · poss 61% · 3-4-2-1 · scorers: Dominic Calvert-Lewin 51'
- GW8 A Sunderland 0–0 · xG 0.76–0.83 · poss 50% · 3-4-2-1 · scorers: none
- GW9 A Bournemouth 0–2 · xG 0.71–1.29 · poss 56% · 3-4-2-1 · scorers: none
- GW10 H Tottenham Hotspur 1–0 · xG 1.96–0.72 · poss 38% · 3-4-2-1 · scorers: Noah Okafor 79'
- GW11 A Chelsea 4–1 · xG 2.77–0.64 · poss 43% · 3-4-2-1 · scorers: Noah Okafor 28', Dominic Calvert-Lewin 53', Noah Okafor 58', Brenden Aaronson 90'
- GW12 H Coventry City 3–0 · xG 2.82–0.58 · poss 54% · 3-4-2-1 · scorers: Dominic Calvert-Lewin 40', Sean Longstaff 45', Sean Longstaff 66'
- GW13 A Manchester City 0–2 · xG 0.49–1.03 · poss 49% · 3-4-2-1 · scorers: none
- GW14 H Ipswich Town 2–1 · xG 1.14–0.44 · poss 58% · 3-4-2-1 · scorers: Dominic Calvert-Lewin 4', Dominic Calvert-Lewin 90'
- GW15 A Liverpool FC 0–0 · xG 1.16–2.40 · poss 48% · 3-4-2-1 · scorers: none
- GW16 H Fulham 3–0 · xG 3.93–0.32 · poss 55% · 3-4-2-1 · scorers: Dominic Calvert-Lewin 78', Daniel James 86', Dominic Calvert-Lewin 90'
- GW17 A Aston Villa 0–2 · xG 0.76–1.66 · poss 42% · 3-4-2-1 · scorers: none
### Corner takers observed (LiveScore Block L)
- Anton Stach: 26 corners (17 left, 9 right)
- Harry Wilson: 6 corners (1 left, 5 right)
- Sean Longstaff: 6 corners (6 left, 0 right)
- Daniel James: 1 corners (1 left, 0 right, 1 short)
