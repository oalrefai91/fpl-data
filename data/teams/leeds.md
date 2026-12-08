# Leeds United — data doc
*Feeder-written (2026-12-08 07:42 UTC); do not edit. Narrative: `profiles/teams/leeds.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-08 07:42 UTC)
**Manager:** Daniel Farke · **Venue:** Elland Road · **SofaScore:** https://www.sofascore.com/football/team/leeds-united/34 · **FPL code:** LEE
**Table:** 5th, 23 pts (6W 5D 3L, GF 19 GA 12) · Home 5th (4-3-0, 12:4) · Away 10th (2-2-3, 7:8)
**Standing context (F15):** 24 league games left · points v 4th -1, v 5th +0, v 17th (last safe) +11, v 18th +11 · goal difference +7
**Suspension watch (D7, all players of the club):** Bogle — ⚠ 5/5 yellows — at the threshold, check the ban was served; Ampadu — 🟨 **ONE FROM A BAN** (4/5 before GW19); Calvert-Lewin — 🟨 2 from a ban (3/5) [FPL]
**Goal timing & game state (F17, 14 league matches):** goals after 75′ — for 5/19 (26%), against 2/12 (17%) · scored first 7, conceded first 5 (36% of matches), goalless 2 · points from losing positions 5 of 18 (6 matches behind at some point) · points from winning positions 19 of 24 (8 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Muharemović (DEF) 11.0/90, hit 9/14; Ampadu (MID) 11.4/90, hit 6/14; Elvedi (DEF) 9.5/90, hit 6/12; Justin (DEF) 7.5/90, hit 4/14; Stach (MID) 10.6/90, hit 3/13; Bijol (DEF) 13.6/90, hit 2/6
**Manager tenure (F13, SofaScore):** Daniel Farke since 04 Jul 2023 · 164 matches in charge, all competitions (83W 43D 38L) · 14 league matches this season · contract to 30 Jun 2027 · previous club Borussia M'gladbach · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Manchester United — last 4: Oct 2026 Premier League Leeds United 1–1 Manchester United (yellows 2–2, xG 1.41–0.92); Apr 2026 Premier League Manchester United 1–2 Leeds United (yellows 3–2, reds 1–0, xG 1.27–2.57); Jan 2026 Premier League Leeds United 1–1 Manchester United (yellows 0–1, xG 0.90–1.59); Feb 2023 Premier League Leeds United 0–2 Manchester United (yellows 2–1, xG 1.81–1.12) · 13 yellows in 4 | v Nottingham Forest — last 4: Aug 2026 EFL Cup Nottingham Forest 0–2 Leeds United (yellows 4–3, xG 1.21–2.58); Aug 2026 Premier League Nottingham Forest 0–1 Leeds United (yellows 2–1, xG 0.66–0.47); Feb 2026 Premier League Leeds United 3–1 Nottingham Forest (yellows 1–1, xG 2.83–1.33); Nov 2025 Premier League Nottingham Forest 3–1 Leeds United (yellows 2–1, xG 2.55–0.74) · 15 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 49.7%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 0.8/match (line height), fast breaks 0.8/match (season), both sides' xG 2.43/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 13 (permanent 5, loan 2, free 0, loan returns 6) · out 14 · flags: Joël Piroe: still in an FPL set-piece order — use #2 or observation — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 14 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 20.40 | 11 | Big chances against | 25 | 4 |
| xGOT | 17.75 | 13 | Box shots against | 99 | 2 |
| xA | 9.24 | 17 | Corners against | 54 | 2 |
| Shots | 182 | 13 | Crosses faced | 238 | 9 |
| SoT | 55 | 13 | Dribbled past | 102 | 11 |
| Big chances | 39 | 7 | Errors→shot | 7 | 2 |
| Shots in box | 119 | 14 | GK goals prevented | 2.93 | 4 |
| Corners | 62 | 13 | Clearances | 417 | 5 |
| Crosses | 280 | 4 | Tackles | 251 | 6 |
| Fast breaks | 11 | 16 | Interceptions | 132 | 7 |
| FK shots | 7 | 7 | Def. contributions | 850 | 4 |
| Possession % | 48.29 | 12 | Aerial % | 52.26 | 5 |
| Pass % | 79.36 | 13 | Duel % | 51.91 | 4 |
| Long balls | 471 | 9 | Fouls | 184 | 15 |
| Dribbles | 105 | 7 | Yellows | 25 | 4 |
| Shots against | 171 | 7 | Km covered | 1658 | 3 |
| SoT against | 53 | 6 | Sprints | 1611 | 7 |
Per match: xG 1.46 · xGOT 1.27 · shots 13.0 · shots against 12.2 · big chances 2.8 for / 1.8 against · corners 4.4 / 3.9 · crosses 20.0 / 17.0 · possession 48.3%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9 | A | Bournemouth | 0–2 | 0.71/— | 1.29/— | 56 | 10/11 | 1/5 | 3/5 | 2/3 | 1/2 | 4/4 | 21/5 v 10/2 | 0/1 |
| 10 | H | Tottenham Hotspur | 1–0 | 1.96/— | 0.72/— | 38 | 16/7 | 4/4 | 11/5 | 4/0 | 4/1 | 6/4 | 30/5 v 24/6 | 1/2 |
| 11 | A | Chelsea | 4–1 | 2.77/— | 0.64/— | 43 | 21/14 | 8/3 | 13/7 | 4/5 | 7/0 | 2/3 | 16/6 v 15/3 | 2/7 |
| 12 | H | Coventry City | 3–0 | 2.82/— | 0.58/— | 54 | 22/8 | 6/3 | 16/4 | 6/4 | 6/1 | 9/3 | 22/5 v 15/1 | 1/1 |
| 13 | A | Manchester City | 0–2 | 0.49/— | 1.03/— | 49 | 9/11 | 1/3 | 5/9 | 3/4 | 1/2 | 5/5 | 23/2 v 7/1 | 0/1 |
| 14 | H | Ipswich Town | 2–1 | 1.14/— | 0.44/— | 58 | 10/6 | 3/1 | 7/5 | 3/1 | 4/2 | 3/2 | 15/4 v 10/2 | 1/1 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9 | A | Bournemouth | 0–2 | 3-4-2-1 | 15/12 | 2/2 | 0/0 | 520/420 | 64/63 | Joseph (Knee Injury) | Scott (Muscle Injury), Tóth (Hamstring Injury), Araujo (Thigh Injury) | Michael Salisbury |
| 10 | H | Tottenham Hotspur | 1–0 | 3-4-2-1 | 11/16 | 2/3 | 0/0 | 311/531 | 54/61 | Joseph (Knee Injury), Stach (Foot Injury; doubtful) | Bergvall (Physical Discomfort), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury) | John Brooks |
| 11 | A | Chelsea | 4–1 | 3-4-2-1 | 16/6 | 3/1 | 0/0 | 407/557 | 52/63 | Joseph (Knee Injury) | Pedro (Muscle Injury), Lacroix (Hamstring Injury), James (Knee Injury) | Michael Oliver |
| 12 | H | Coventry City | 3–0 | 3-4-2-1 | 12/11 | 1/1 | 0/0 | 460/400 | 46/72 | Joseph (Knee Injury) | Amenda (Calf Injury), Eccles (Knock Injury), Woolfenden (Knee Injury), Awoniyi (Ankle Injury), Yirenkyi (Knock Injury; doubtful) | Paul Tierney |
| 13 | A | Manchester City | 0–2 | 3-4-2-1 | 13/9 | 0/0 | 0/0 | 471/512 | 55/48 | Bogle (ban (yellows)), Joseph (Knee Injury), Gudmundsson (Back Injury; doubtful) | — | Chris Kavanagh |
| 14 | H | Ipswich Town | 2–1 | 3-4-2-1 | 14/12 | 2/3 | 0/0 | 564/414 | 76/63 | James (Hamstring Injury), Joseph (Knee Injury) | Palacios (Hamstring Injury), Furlong (Knee Injury; doubtful) | Josh Smith |
Per match: fouls 13.1 / 11.4 · yellows 1.79 / 2.00 · reds 0 / 0 (season) · offsides forced 2.1, committed 2.1 · crosses attempted 20.0 / faced 17.0. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (7): xG 1.74 for / 0.90 against per match · Away (7): xG 1.19 / 1.28. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW14 H v Ipswich Town 2–1 (Sat 05 Dec 15:00 UTC) — formation 3-4-2-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| James Trafford | G | 90 | 6 | 0.00 | 0.00 | 0 | 0 | 0 | 0 | 30 |
| James Justin | D | 76 | 6.5 | 0.00 | 0.00 | 0 | 0 | 4 | 0 | 52 |
| Nico Elvedi | D | 90 | 7.9 | 0.00 | 0.18 | 1 | 0 | 12 | 0 | 111 |
| Tarik Muharemović | D | 90 | 7.3 | 0.00 | 0.04 | 1 | 0 | 12 | 1 | 116 |
| Jayden Bogle | M | 90 | 7 | 0.02 | 0.06 | 0 | 1 | 7 | 3 | 62 |
| Ethan Ampadu | M | 90 | 7 | 0.00 | 0.05 | 2 | 0 | 5 | 0 | 92 |
| Ao Tanaka | M | 76 | 6.8 | 0.00 | 0.03 | 0 | 0 | 5 | 0 | 58 |
| Gabriel Gudmundsson | M | 90 | 6.9 | 0.04 | 0.01 | 0 | 1 | 5 | 1 | 81 |
| Sean Longstaff | F | 64 | 6.6 | 0.00 | 0.03 | 2 | 0 | 1 | 4 | 34 |
| Noah Okafor | F | 45 | 6.2 | 0.03 | 0.00 | 0 | 1 | 0 | 2 | 25 |
| Dominic Calvert-Lewin | F | 90 | 7.9 | 0.89 | 0.01 | 0 | 4 | 0 | 0 | 39 |
Subs used: Brenden Aaronson (44'), Anton Stach (26'), Harry Wilson (14'), Lukas Nmecha (14'), Jaka Bijol (1')
Goals: 4' Dominic Calvert-Lewin (assist Nico Elvedi) [own]; 68' Florentino Luís (assist Jack Clarke) [opp]; 90' Dominic Calvert-Lewin (assist Lukas Nmecha) [own]
Substitutions (own): 46' Brenden Aaronson for Noah Okafor; 64' Anton Stach for Sean Longstaff; 76' Harry Wilson for Ao Tanaka; 76' Lukas Nmecha for James Justin; 90' Jaka Bijol for Brenden Aaronson
Cards: 6' Abdoul Ouattara (yellow, opp); 45' Julio Enciso (yellow, opp); 45' James Justin (yellow, own); 71' Saša Lukić (yellow, opp); 86' Harry Wilson (yellow, own)
**Baseline XI change vs GW13 (3-4-2-1 → 3-4-2-1):** in — Gabriel Gudmundsson, Jayden Bogle; out — Joe Rodon, Melvin Bard.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 9 | A Bournemouth | 31' | AGAINST | Evanilson | Justin Kluivert | [no Understat] | — |
| 9 | A Bournemouth | 90' | AGAINST | Amine Adli | Eli Junior Kroupi | [no Understat] | — |
| 10 | H Tottenham Hotspur | 79' | FOR | Noah Okafor | — | [no Understat] | — |
| 11 | A Chelsea | 25' | AGAINST | Emmanuel Emegha | Morgan Rogers | [no Understat] | — |
| 11 | A Chelsea | 28' | FOR | Noah Okafor | Dominic Calvert-Lewin | [no Understat] | — |
| 11 | A Chelsea | 53' | FOR | Dominic Calvert-Lewin | — | penalty | — |
| 11 | A Chelsea | 58' | FOR | Noah Okafor | — | [no Understat] | — |
| 11 | A Chelsea | 90' | FOR | Brenden Aaronson | Harry Wilson | [no Understat] | — |
| 12 | H Coventry City | 40' | FOR | Dominic Calvert-Lewin | Sean Longstaff | [no Understat] | — |
| 12 | H Coventry City | 45' | FOR | Sean Longstaff | Ethan Ampadu | [no Understat] | — |
| 12 | H Coventry City | 66' | FOR | Sean Longstaff | Gabriel Gudmundsson | [no Understat] | — |
| 13 | A Manchester City | 28' | AGAINST | Enzo Fernández | Jérémy Doku | [no Understat] | — |
| 13 | A Manchester City | 40' | AGAINST | Erling Haaland | Iliman Ndiaye | [no Understat] | — |
| 14 | H Ipswich Town | 4' | FOR | Dominic Calvert-Lewin | Nico Elvedi | [no Understat] | — |
| 14 | H Ipswich Town | 68' | AGAINST | Florentino Luís | Jack Clarke | [no Understat] | — |
| 14 | H Ipswich Town | 90' | FOR | Dominic Calvert-Lewin | Lukas Nmecha | [no Understat] | — |
Scored 19: [no Understat] 9, open play 5, corner 2, direct FK 1, own goal 1, penalty 1 · Conceded 12: [no Understat] 6, open play 5, corner 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW12 FOR v Coventry City 40' Dominic Calvert-Lewin (assist Sean Longstaff): — no commentary line — · before: 37' Foul by Bobby Thomas (Coventry City). ‹ 37' Noah Okafor (Leeds United) wins a free kick in the defensive half. ‹ 36' Offside, Coventry City. Sidiki Cherif is caught offside.
- GW12 FOR v Coventry City 45' Sean Longstaff (assist Ethan Ampadu): — no commentary line — · before: 45' Fourth official has announced 1 minutes of added time. ‹ 40' Foul by Milan van Ewijk (Coventry City). ‹ 40' Noah Okafor (Leeds United) wins a free kick in the attacking half.
- GW12 FOR v Coventry City 66' Sean Longstaff (assist Gabriel Gudmundsson): — no commentary line — · before: 65' Attempt blocked. Gustavo Hamer (Coventry City) right footed shot from outside the box is bl ‹ 65' Foul by Matt Grimes (Coventry City). ‹ 65' Dominic Calvert-Lewin (Leeds United) wins a free kick in the defensive half.
- GW13 AG v Manchester City 28' Enzo Fernández (assist Jérémy Doku): — no commentary line — · before: 26' Attempt blocked. James Justin (Leeds United) right footed shot from outside the box is bloc ‹ 26' Attempt blocked. James Justin (Leeds United) left footed shot from outside the box is block ‹ 25' Handball by Ayyoub Bouaddi (Manchester City).
- GW13 AG v Manchester City 40' Erling Haaland (assist Iliman Ndiaye): — no commentary line — · before: 38' Foul by Ao Tanaka (Leeds United). ‹ 38' Abdukodir Khusanov (Manchester City) wins a free kick in the defensive half. ‹ 37' Foul by Ethan Ampadu (Leeds United).
- GW14 FOR v Ipswich Town 4' Dominic Calvert-Lewin (assist Nico Elvedi): — no commentary line — · before: 2' Attempt blocked. Gabriel Gudmundsson (Leeds United) left footed shot from outside the box is ‹  First Half begins. ‹  Lineups are announced and players are warming up.
- GW14 AG v Ipswich Town 68' Florentino Luis (assist Jack Clarke): — no commentary line — · before: 65' Attempt blocked. Leif Davis (Ipswich Town) header from the centre of the box is blocked. As ‹ 65' Corner, Ipswich Town. Conceded by Nico Elvedi. ‹ 64' Substitution, Ipswich Town. Jack Clarke replaces Julio Enciso.
- GW14 FOR v Ipswich Town 90+1' Dominic Calvert-Lewin (assist Lukas Nmecha): — no commentary line — · before: 90' Attempt blocked. Harry Wilson (Leeds United) left footed shot from the centre of the box is ‹ 90' Fourth official has announced 3 minutes of added time. ‹ 88' Substitution, Ipswich Town. Cédric Kipré replaces Abdoul Ouattara.

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW9 A v Bournemouth 31' Evanilson: no structured culprit — reports only
- GW9 A v Bournemouth 90' Amine Adli: no structured culprit — reports only
  · GW9 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Sean Longstaff, James Trafford [CONFIRMED — SofaScore error flag]
- GW11 A v Chelsea 25' Emmanuel Emegha: no structured culprit — reports only
  · GW11 other flags: James Justin lastManTackle 1
- GW13 A v Manchester City 28' Enzo Fernández: no structured culprit — reports only
- GW13 A v Manchester City 40' Erling Haaland: no structured culprit — reports only
  · GW13 other flags: Joe Rodon lastManTackle 1; Ethan Ampadu errorLeadToAShot 1
- GW14 H v Ipswich Town 68' Florentino Luís: no structured culprit — reports only
  · GW14 other flags: Tarik Muharemović errorLeadToAShot 1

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

**Corners (E10 data layer):** observed takers GW1–14 [CONFIRMED — LiveScore Block L, 39 corners; side L/R as LiveScore records it; foot from SofaScore]: Anton Stach 26 (17L/9R, both foot); Harry Wilson 6 (1L/5R, left foot); Sean Longstaff 6 (6L/0R, right foot); Daniel James 1 (1L/0R, 1 short, right foot). First contact on corners that ended in a shot (Understat) — for: Tarik Muharemovic 3 (3 headed), Jayden Bogle 3 — 1 goal, Dominic Calvert-Lewin 2 (1 headed) — 1 goal, Ao Tanaka 2, Noah Okafor 2 · against (who beat them): Nathan Collins 2 (2 headed), Luke O&#039;Nien 2 (1 headed), Nikola Milenkovic 1 (1 headed), Igor Jesus 1 (1 headed), Thiago 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 39.0 (rank 15 of 20, 1 = highest line) · block length 22.1 (rank 12, 1 = most compact) · width 67.0. Per match: GW9 A v Bournemouth 3-4-2-1: back line 37, front 59, length 22, width 70 (56% poss); GW10 H v Tottenham Hotspur 3-4-2-1: back line 39, front 69, length 30, width 69 (38% poss); GW11 A v Chelsea 3-4-2-1: back line 41, front 62, length 21, width 68 (43% poss); GW12 H v Coventry City 3-4-2-1: back line 38, front 62, length 24, width 65 (54% poss); GW13 A v Manchester City 3-4-2-1: back line 44, front 59, length 15, width 64 (49% poss); GW14 H v Ipswich Town 3-4-2-1: back line 39, front 64, length 25, width 72 (58% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 0.79/match and 2.3 pts/match v 1.65 and 1.5 against the rest → **struggles — chance creation drops** (threshold: xG v LB at least 90% of the rest). GW1 A v Nottingham Forest 1–0, xG 0.47, box shots 6, poss 44%; GW8 A v Sunderland 0–0, xG 0.76, box shots 7, poss 50%; GW14 H v Ipswich Town 2–1, xG 1.14, box shots 7, poss 58%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Stach 5, Elvedi 1, Tanaka 1** · FPL editorial order: Longstaff #1, Stach #2, Wilson #3
- Direct free-kick shooters: **Stach 4** · FPL order: Stach #1, Wilson #2, Longstaff #3
- Penalties taken: **—** · FPL order: Calvert-Lewin #1, Nmecha #2, Piroe #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Stach 2, Wilson 1**
- Corner targets (headed shots from corners): **Muharemovic 3, Calvert-Lewin 1, Justin 1** · corner shots 15
- **DISAGREEMENT:** observed corner taker Anton Stach (5) v FPL #1 Longstaff — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** none in the top quartile · club total 14 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 359 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 6.83, field tilt 43.6, possession 44.2%, box entries 5, direct speed 2.49, SCA 20; GW2: PPDA 11.73, field tilt 41.1, possession 47.1%, box entries 7, direct speed 2.56, SCA 24; GW3: PPDA 11.61, field tilt 33.9, possession 33.7%, box entries 7, direct speed 2.89, SCA 18; GW4: PPDA 11.54, field tilt 46.8, possession 50.6%, box entries 14, direct speed 2.29, SCA 28; GW5: PPDA 9, field tilt 40.1, possession 50.9%, box entries 6, direct speed 2.29, SCA 21; GW6: PPDA 10.03, field tilt 29.2, possession 41.8%, box entries 6, direct speed 2.72, SCA 18; GW7: PPDA 7.91, field tilt 59.9, possession 61.1%, box entries 7, direct speed 2.15, SCA 24; GW8: PPDA 8.33, field tilt 50.2, possession 49.3%, box entries 8, direct speed 2.43, SCA 20; GW9: PPDA 9.67, field tilt 55.8, possession 56.4%, box entries 9, direct speed 2.29, SCA 18; GW10: PPDA 9.55, field tilt 40, possession 39.4%, box entries 10, direct speed 3.05, SCA 30; GW11: PPDA 11.18, field tilt 50.9, possession 43.8%, box entries 14, direct speed 2.32, SCA 42; GW12: PPDA 8.92, field tilt 58.8, possession 53.3%, box entries 14, direct speed 2.29, SCA 44; GW13: PPDA 7.06, field tilt 42.6, possession 48.4%, box entries 7, direct speed 1.91, SCA 18; GW14: PPDA 8.74, field tilt 55.1, possession 57.6%, box entries 10, direct speed 2.23, SCA 19

**Zone 14 (C13, SofaScore heat-map points, 14 league matches):** for 27.8/match (rank 13 of 20) · conceded 29.5/match (rank 10 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 3.9/match · allowed 5.8/match · PPDA 9.0. Per match for/allowed: GW3 8/6; GW4 9/5; GW5 0/4; GW6 1/11; GW7 5/4; GW8 5/5 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 3-4-2-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: James Trafford (16, 3/3)
- DEF: James Justin (16, 3/3), Tarik Muharemović (16, 3/3), Nico Elvedi (15, 3/3)
- MID: Ethan Ampadu (16, 3/3), Ao Tanaka (16, 3/3), Jayden Bogle (13, 2/3), Gabriel Gudmundsson (13, 2/3), Sean Longstaff (11, 3/3), Brenden Aaronson (1, 0/3)
- FWD: Dominic Calvert-Lewin (16, 3/3)
- Contested slots: none · Excluded (FPL flag): none
- Absent last match (E12, SofaScore list): James (Hamstring Injury), Joseph (Knee Injury)
- Substitutions this season (C3): GW12 70' Noah Okafor→Brenden Aaronson GAME-STATE; GW12 70' Sean Longstaff→Harry Wilson GAME-STATE; GW13 78' Nico Elvedi→Brenden Aaronson CHASING; GW13 70' Noah Okafor→Lukas Nmecha CHASING; GW13 46' James Justin→Daniel James HALF-TIME; GW13 46' Sean Longstaff→Harry Wilson HALF-TIME; GW13 46' Ao Tanaka→Anton Stach HALF-TIME; GW14 90' Brenden Aaronson→Jaka Bijol LATE; GW14 76' Ao Tanaka→Harry Wilson TACTICAL; GW14 76' James Justin→Lukas Nmecha CARD-RISK; GW14 64' Sean Longstaff→Anton Stach TACTICAL; GW14 46' Noah Okafor→Brenden Aaronson HALF-TIME

### First-choice players and absences (F14) — generated 2026-12-08 07:42 UTC
First choice = starter baseline (GK, 3 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | James Trafford | start weight 16 | OK | a | — | — |
| CB | Tarik Muharemović | start weight 16 | OK | a | Jaka Bijol | — |
| CB | Nico Elvedi | start weight 15 | OK | a 100% | Jaka Bijol | — |
| CB | Joe Rodon | start weight 3 | OK | a 100% | Jaka Bijol | — |
| xGI #1 | Dominic Calvert-Lewin | xGI 7.77 | OK | a 100% | Anton Stach | — |
| xGI #2 | Jayden Bogle | xGI 3.52 | OK | a 100% | Anton Stach | — |
| Penalties #1 (FPL) | Calvert-Lewin | FPL order | OK | a 100% | Nmecha | — |
| Direct FK #1 (FPL) | Stach | FPL order | OK | a 100% | Wilson | — |
| Corners (observed) | Anton Stach | 26 corners taken | OK | a 100% | Harry Wilson | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 A Nottingham Forest: Nico Elvedi (did not start) · GW2 H Brentford: Nico Elvedi (did not start) · GW3 A Brighton & Hove Albion: Joe Rodon (Hamstring Injury) · GW4 H Newcastle United: Joe Rodon (Hamstring Injury) · GW5 H Crystal Palace: Joe Rodon (Hamstring Injury) · GW6 A Arsenal: Joe Rodon (Hamstring Injury) · GW7 H Manchester United: Joe Rodon (Hamstring Injury) · GW8 A Sunderland: Nico Elvedi (did not start), Joe Rodon (Hamstring Injury) · GW9 A Bournemouth: Joe Rodon (did not start) · GW10 H Tottenham Hotspur: Joe Rodon (did not start) · GW11 A Chelsea: Joe Rodon (did not start) · GW12 H Coventry City: Joe Rodon (did not start) · GW13 A Manchester City: Jayden Bogle (ban (yellows)) · GW14 H Ipswich Town: Joe Rodon (did not start)

### Next fixtures (all competitions)
- Sat 12 Dec 15:00 UTC · Premier League R15 · A v Liverpool FC
- Sat 19 Dec 15:00 UTC · Premier League R16 · H v Fulham
- Sat 26 Dec 12:30 UTC · Premier League R17 · A v Aston Villa
- Tue 29 Dec 19:30 UTC · Premier League R18 · A v Hull City
- Fri 01 Jan 20:00 UTC · Premier League R19 · H v Everton
- Wed 06 Jan 20:15 UTC · Premier League R20 · H v Manchester City

### FPL availability flags (players with league minutes this season)
Okafor — Knock - 75% chance of playing (75%); James — Hamstring injury - Unknown return date (0%)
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
### Corner takers observed (LiveScore Block L)
- Anton Stach: 26 corners (17 left, 9 right)
- Harry Wilson: 6 corners (1 left, 5 right)
- Sean Longstaff: 6 corners (6 left, 0 right)
- Daniel James: 1 corners (1 left, 0 right, 1 short)
