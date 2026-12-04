# Manchester City — data doc
*Feeder-written (2026-12-04 10:29 UTC); do not edit. Narrative: `profiles/teams/man-city.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-04 10:29 UTC)
**Manager:** Enzo Maresca · **Venue:** Etihad Stadium · **SofaScore:** https://www.sofascore.com/football/team/manchester-city/17 · **FPL code:** MCI
**Table:** 2nd, 26 pts (8W 2D 3L, GF 26 GA 16) · Home 2nd (5-1-1, 14:8) · Away 3rd (3-1-2, 12:8)
**Standing context (F15):** 25 league games left · points v 4th +3, v 5th +4, v 17th (last safe) +14, v 18th +17 · goal difference +10
**Suspension watch (D7, all players of the club):** nobody within 2 yellows of a ban, nobody suspended [FPL]
**Goal timing & game state (F17, 13 league matches):** goals after 75′ — for 5/26 (19%), against 2/16 (12%) · scored first 8, conceded first 5 (38% of matches), goalless 0 · points from losing positions 4 of 15 (5 matches behind at some point) · points from winning positions 25 of 27 (9 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Khusanov (DEF) 8.3/90, hit 4/10; Anderson (MID) 11.0/90, hit 3/13; Ndiaye (MID) 7.2/90, hit 2/13; Matheus N. (DEF) 7.0/90, hit 2/9; Guéhi (DEF) 6.5/90, hit 2/12; Gvardiol (DEF) 7.2/90, hit 1/13
**Manager tenure (F13, SofaScore):** Enzo Maresca since 01 Jul 2026 · 20 matches in charge, all competitions (12W 3D 5L) · 13 league matches this season · contract to 30 Jun 2029 · previous club Chelsea · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Manchester United — last 4: Sep 2026 Premier League Manchester United 0–1 Manchester City (yellows 1–2, reds 0–1, xG 1.00–1.10); Jan 2026 Premier League Manchester United 2–0 Manchester City (yellows 2–3, xG 2.24–0.46); Sep 2025 Premier League Manchester City 3–0 Manchester United (yellows 0–0, xG 2.63–1.52); Apr 2025 Premier League Manchester United 0–0 Manchester City (yellows 3–2, xG 0.91–0.49) · 13 yellows in 4
**Archetype (F5):** used **?** — no code — gap — only 1 of the last 6 GWs have PPDA and possession (needs 3) · signals, last 6 league matches: possession 59.5%, PPDA 8.4 (Understat, 1 matches; lower = harder press), opponent offsides forced 1.8/match (line height), fast breaks 1.3/match (season), both sides' xG 2.46/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 17 (permanent 10, loan 0, free 0, loan returns 7) · out 19 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 13 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 24.03 | 4 | Big chances against | 34 | 12 |
| xGOT | 21.72 | 3 | Box shots against | 90 | 2 |
| xA | 18.50 | 1 | Corners against | 55 | 6 |
| Shots | 191 | 6 | Crosses faced | 188 | 2 |
| SoT | 65 | 6 | Dribbled past | 88 | 5 |
| Big chances | 43 | 3 | Errors→shot | 7 | 6 |
| Shots in box | 147 | 2 | GK goals prevented | -0.34 | 10 |
| Corners | 77 | 3 | Clearances | 257 | 18 |
| Crosses | 228 | 9 | Tackles | 176 | 18 |
| Fast breaks | 17 | 8 | Interceptions | 87 | 20 |
| FK shots | 3 | 15 | Def. contributions | 549 | 20 |
| Possession % | 62.15 | 2 | Aerial % | 53.67 | 3 |
| Pass % | 88.04 | 2 | Duel % | 51.10 | 7 |
| Long balls | 389 | 13 | Fouls | 139 | 5 |
| Dribbles | 153 | 1 | Yellows | 18 | 2 |
| Shots against | 133 | 1 | Km covered | 1471 | 18 |
| SoT against | 49 | 7 | Sprints | 1343 | 18 |
Per match: xG 1.85 · xGOT 1.67 · shots 14.7 · shots against 10.2 · big chances 3.3 for / 2.6 against · corners 5.9 / 4.2 · crosses 17.5 / 14.5 · possession 62.2%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8 | A | Aston Villa | 1–2 | 1.56/2.29 | 0.61/0.65 | 64 | 15/8 | 7/2 | 12/6 | 4/3 | 4/2 | 7/4 | 22/9 v 5/0 | 1/2 |
| 9 | H | Brighton & Hove Albion | 0–1 | 1.64/— | 1/— | 62 | 21/7 | 6/3 | 19/6 | 8/1 | 5/4 | 8/2 | 24/10 v 7/2 | 2/2 |
| 10 | A | Nottingham Forest | 1–3 | 1.76/— | 1.06/— | 78 | 12/11 | 4/5 | 10/7 | 4/3 | 3/1 | 7/3 | 23/7 v 12/2 | 2/0 |
| 11 | H | Fulham | 1–1 | 1.87/— | 0.74/— | 58 | 15/5 | 3/4 | 12/4 | 8/1 | 2/1 | 8/6 | 17/5 v 13/3 | 2/2 |
| 12 | A | Arsenal | 2–2 | 1.04/— | 1.95/— | 44 | 15/13 | 5/5 | 10/11 | 6/3 | 1/6 | 3/6 | 12/5 v 15/4 | 3/0 |
| 13 | H | Leeds United | 2–0 | 1.03/— | 0.49/— | 51 | 11/9 | 3/1 | 9/5 | 4/3 | 2/1 | 5/5 | 7/1 v 23/2 | 1/0 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8 | A | Aston Villa | 1–2 | 4-2-3-1 | 17/21 | 4/4 | 0/0 | 543/314 | 48/26 | Semenyo (Leg Injury), Nunes (Physical Discomfort; doubtful) | Wan-Bissaka (Hamstring Injury), Onana (Cruciate Ligament Injury), Ruggeri (Hamstring Injury) | Peter Bankes |
| 9 | H | Brighton & Hove Albion | 0–1 | 4-3-3 | 9/13 | 0/3 | 0/0 | 611/373 | 63/36 | Semenyo (Leg Injury) | Ferguson (Ankle Injury), Azeez (Muscle Injury), Kadıoğlu (Hip Injury), Mitoma (Hamstring Injury), Struijk (Lack of Fitness), Tzimas (Cruciate Ligament Injury), Yohanna (Knock Injury) | Craig Pawson |
| 10 | A | Nottingham Forest | 1–3 | 4-2-3-1 | 7/13 | 0/4 | 0/0 | 771/208 | 79/38 | Semenyo (Leg Injury) | Domínguez (Knock Injury), Savona (Knee Injury) | Samuel Barrott |
| 11 | H | Fulham | 1–1 | 4-2-3-1 | 8/11 | 1/3 | 0/0 | 597/427 | 43/35 | Semenyo (Leg Injury), Nunes (injury; doubtful) | Lecomte (Achilles Tendon Injury), Rowe (Hip Injury) | Thomas Bramall |
| 12 | A | Arsenal | 2–2 | 4-2-3-1 | 14/18 | 4/4 | 0/0 | 373/467 | 48/62 | Semenyo (Leg Injury), Cherki (Lack of Fitness; doubtful) | Zubimendi (Hamstring Injury), Rice (Lack of Fitness; doubtful) | John Brooks |
| 13 | H | Leeds United | 2–0 | 4-2-3-1 | 9/13 | 0/0 | 0/0 | 512/471 | 48/55 | — | Bogle (ban (yellows)), Joseph (Knee Injury), Gudmundsson (Back Injury; doubtful) | Chris Kavanagh |
Per match: fouls 10.7 / 14.7 · yellows 1.38 / 2.38 · reds 1 / 1 (season) · offsides forced 2.2, committed 1.4 · crosses attempted 17.5 / faced 14.5. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (7): xG 2.15 for / 1.38 against per match · Away (6): xG 1.49 / 1.04. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW13 H v Leeds United 2–0 (Wed 02 Dec 19:30 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Gianluigi Donnarumma | G | 90 | 6.8 | 0.00 | 0.00 | 0 | 0 | 1 | 0 | 36 |
| Matheus Nunes | D | 90 | 6.8 | 0.00 | 0.01 | 1 | 0 | 12 | 0 | 73 |
| Marc Guéhi | D | 90 | 7.5 | 0.00 | 0.00 | 0 | 0 | 13 | 0 | 70 |
| Abdukodir Khusanov | D | 90 | 7.3 | 0.07 | 0.00 | 0 | 1 | 10 | 0 | 65 |
| Joško Gvardiol | D | 90 | 7.2 | 0.00 | 0.03 | 0 | 0 | 10 | 0 | 97 |
| Elliot Anderson | M | 75 | 7 | 0.05 | 0.03 | 0 | 1 | 1 | 1 | 81 |
| Ayyoub Bouaddi | M | 90 | 7.1 | 0.03 | 0.01 | 0 | 1 | 5 | 0 | 56 |
| Iliman Ndiaye | M | 62 | 7.3 | 0.09 | 0.03 | 1 | 3 | 0 | 1 | 52 |
| Enzo Fernández | M | 82 | 7.3 | 0.11 | 0.06 | 2 | 1 | 0 | 2 | 54 |
| Jérémy Doku | M | 82 | 7.5 | 0.06 | 0.29 | 1 | 1 | 2 | 1 | 56 |
| Erling Haaland | F | 90 | 7.4 | 0.57 | 0.01 | 1 | 1 | 4 | 0 | 31 |
Subs used: Antoine Semenyo (28'), Mateo Kovačić (15'), Nico O'Reilly (8'), Allan (8')
Goals: 28' Enzo Fernández (assist Jérémy Doku) [own]; 40' Erling Haaland (assist Iliman Ndiaye) [own]
Substitutions (own): 62' Antoine Semenyo for Iliman Ndiaye; 75' Mateo Kovačić for Elliot Anderson [injury]; 82' Allan for Jérémy Doku; 82' Nico O'Reilly for Enzo Fernández
Cards: none
**Baseline XI change vs GW12 (4-2-3-1 → 4-2-3-1):** in — none; out — none.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 8 | A Aston Villa | 6' | AGAINST | Nicolas Jackson | John McGinn | open play | 0.12 |
| 8 | A Aston Villa | 52' | FOR | Erling Haaland | Iliman Ndiaye | set piece | 0.53 |
| 8 | A Aston Villa | 60' | AGAINST | Nicolas Jackson | Ibrahim Mbaye | open play | 0.08 |
| 9 | H Brighton & Hove Albion | 11' | AGAINST | Yasin Ayari | Maxim De Cuyper | [no Understat] | — |
| 10 | A Nottingham Forest | 6' | AGAINST | Jair | — | [no Understat] | — |
| 10 | A Nottingham Forest | 18' | AGAINST | Liam Delap | Xaver Schlager | [no Understat] | — |
| 10 | A Nottingham Forest | 52' | FOR | Rayan Cherki | — | [no Understat] | — |
| 10 | A Nottingham Forest | 73' | AGAINST | Liam Delap | Morgan Gibbs-White | [no Understat] | — |
| 11 | H Fulham | 16' | AGAINST | Rodrigo Muniz | Oscar Bobb | [no Understat] | — |
| 11 | H Fulham | 57' | FOR | Elliot Anderson | — | [no Understat] | — |
| 12 | A Arsenal | 34' | FOR | Erling Haaland | Joško Gvardiol | [no Understat] | — |
| 12 | A Arsenal | 40' | AGAINST | Kai Havertz | Mikel Merino | [no Understat] | — |
| 12 | A Arsenal | 48' | FOR | Enzo Fernández | Ayyoub Bouaddi | [no Understat] | — |
| 12 | A Arsenal | 83' | AGAINST | Jurriën Timber | — | [no Understat] | — |
| 13 | H Leeds United | 28' | FOR | Enzo Fernández | Jérémy Doku | [no Understat] | — |
| 13 | H Leeds United | 40' | FOR | Erling Haaland | Iliman Ndiaye | [no Understat] | — |
Scored 26: open play 16, [no Understat] 6, corner 2, direct FK 1, set piece 1 · Conceded 16: open play 7, [no Understat] 7, own goal 1, penalty 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW11 AG v Fulham 16' Rodrigo Muniz (assist Oscar Bobb): — no commentary line — · before: 14' Foul by Ryan Sessegnon (Fulham). ‹ 14' Elliot Anderson (Manchester City) wins a free kick in the defensive half. ‹ 14' Oscar Bobb (Fulham) wins a free kick in the defensive half.
- GW11 FOR v Fulham 57' Elliot Anderson: — no commentary line — · before: 55' Foul by Shea Charles (Fulham). ‹ 55' Ayyoub Bouaddi (Manchester City) wins a free kick in the defensive half. ‹ 52' Attempt blocked. Phil Foden (Manchester City) left footed shot from the centre of the box i
- GW12 FOR v Arsenal 34' Erling Haaland (assist Josko Gvardiol): — no commentary line — · before: 33' Enzo Fernández (Manchester City) wins a free kick in the defensive half. ‹ 33' Foul by Mikel Merino (Arsenal). ‹ 32' Attempt blocked. Enzo Fernández (Manchester City) right footed shot from the right side of 
- GW12 AG v Arsenal 40' Kai Havertz (assist Mikel Merino): — no commentary line — · before: 39' Christos Tzolis (Arsenal) wins a free kick in the defensive half. ‹ 39' Foul by Matheus Nunes (Manchester City). ‹ 39' Iliman Ndiaye (Manchester City) is shown the yellow card.
- GW12 FOR v Arsenal 48' Enzo Fernández (assist Ayyoub Bouaddi): — no commentary line — · before: 45' Substitution, Arsenal. Piero Hincapié replaces Riccardo Calafiori. ‹ 45' Second Half begins Arsenal 1, Manchester City 1. ‹ 45+4' First Half ends, Arsenal 1, Manchester City 1.
- GW12 AG v Arsenal 83' Jurrien Timber: — no commentary line — · before: 81' Marc Guéhi (Manchester City) wins a free kick in the defensive half. ‹ 81' Foul by Max Dowman (Arsenal). ‹ 80' Substitution, Arsenal. Max Dowman replaces Noni Madueke.

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW8 A v Aston Villa 6' Nicolas Jackson: no structured culprit — reports only
- GW8 A v Aston Villa 60' Nicolas Jackson: no structured culprit — reports only
  · GW8 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Gianluigi Donnarumma, Marc Guéhi [CONFIRMED — SofaScore error flag]
  · GW8 other flags: Abdukodir Khusanov lastManTackle 1
- GW9 H v Brighton & Hove Albion 11' Yasin Ayari: Matheus Nunes error leading to the goal [CONFIRMED — SofaScore error flag]
- GW10 A v Nottingham Forest 6' Jair: no structured culprit — reports only
- GW10 A v Nottingham Forest 18' Liam Delap: no structured culprit — reports only
- GW10 A v Nottingham Forest 73' Liam Delap: no structured culprit — reports only
  · GW10 error leading to a goal (SofaScore, match level — 3 conceded, the goal is not identified): Joško Gvardiol [CONFIRMED — SofaScore error flag]
  · GW10 other flags: Enzo Fernández errorLeadToAShot 1
- GW11 H v Fulham 16' Rodrigo Muniz: no structured culprit — reports only
  · GW11 other flags: Nico O'Reilly errorLeadToAShot 1
- GW12 A v Arsenal 40' Kai Havertz: no structured culprit — reports only
- GW12 A v Arsenal 83' Jurriën Timber: no structured culprit — reports only
  · GW12 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Gianluigi Donnarumma, Enzo Fernández [CONFIRMED — SofaScore error flag]
  · GW12 other flags: Abdukodir Khusanov lastManTackle 1

### xG by situation (E5, Understat, 8 matches: GW1, 2, 3, 4, 5, 6, 7, 8)
| Situation | Shots for | xG for | Goals for | Shots against | xG against | Goals against |
|---|---|---|---|---|---|---|
| open play | 86 | 15.62 | 16 | 59 | 7.83 | 7 |
| corner | 23 | 2.08 | 2 | 14 | 0.92 | 0 |
| set piece | 7 | 1.13 | 1 | 10 | 0.45 | 0 |
| direct FK | 2 | 0.11 | 1 | 4 | 0.26 | 0 |
| penalty | 0 | 0.00 | 0 | 1 | 0.76 | 1 |
Totals per match: xG 2.37 (npxG 2.37) for, xGA 1.28 (np 1.18) against · dead-ball share of xG 18% for, 23% against · penalties won 0, conceded 1 (E9; includes missed).

**Corner shot zones (E6, Understat; lane from the attacking team's view, side of delivery not published):** for — 23 shots, xG 2.08, 2 goals, headed 6: 6-yard box, central 3 shots, xG 1.01, 0 goals; penalty area, central 7 shots, xG 0.51, 2 goals; penalty area, left 5 shots, xG 0.23, 0 goals · against — 14 shots conceded, xG 0.92, 0 goals, headed 9: penalty area, central 8 shots, xG 0.45, 0 goals; 6-yard box, central 3 shots, xG 0.39, 0 goals; penalty area, right 2 shots, xG 0.06, 0 goals. Delivery type (in/out-swinging) and first-contact winner are video items — see the narrative Set pieces block.

**Set-piece defending (F10, 8 league matches):** corners faced 33 · corner shots conceded 14 (headed 9), xG 0.92, goals 0 · xG per corner faced 0.028 (rank 17 of 20, 1 = weakest) · weak zone: penalty-spot band (0.45 xG, 49% of theirs v 26% league) · signal: **STRONG — no corner pairing against them** [DERIVED] · scheme: not recorded  (claude/set-piece-takers.md)

**Corners (E10 data layer):** observed takers GW1–13 [CONFIRMED — LiveScore Block L, 80 corners; side L/R as LiveScore records it; foot from SofaScore]: Enzo Fernandez 33 (29L/4R, 7 short, right foot); Rayan Cherki 17 (6L/11R, 10 short, both foot); Elliot Anderson 16 (10L/6R, 1 short, right foot); Phil Foden 13 (3L/10R, 1 short, left foot). First contact on corners that ended in a shot (Understat) — for: Elliot Anderson 5, Marc Guehi 3 (2 headed) — 1 goal, Erling Haaland 3, Nico O&#039;Reilly 2 (2 headed), Rúben Dias 2 (1 headed) · against (who beat them): Bobby Thomas 3 (3 headed), Harry Maguire 1 (1 headed), Kevin Danso 1 (1 headed), Trai Hume 1 (1 headed), Alexis Mac Allister 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 42.9 (rank 5 of 20, 1 = highest line) · block length 19.9 (rank 6, 1 = most compact) · width 64.0. Per match: GW8 A v Aston Villa 4-2-3-1: back line 45, front 65, length 20, width 65 (64% poss); GW9 H v Brighton & Hove Albion 4-3-3: back line 45, front 73, length 28, width 61 (62% poss); GW10 A v Nottingham Forest 4-2-3-1: back line 45, front 72, length 27, width 70 (78% poss); GW11 H v Fulham 4-2-3-1: back line 41, front 71, length 30, width 65 (58% poss); GW12 A v Arsenal 4-2-3-1: back line 40, front 57, length 16, width 55 (44% poss); GW13 H v Leeds United 4-2-3-1: back line 37, front 44, length 6, width 61 (51% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 2.64/match and 2.0 pts/match v 1.61 and 2.0 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW5 H v Sunderland 5–3, xG 2.82, box shots 12, poss 55%; GW7 H v Ipswich Town 3–2, xG 3.35, box shots 15, poss 70%; GW10 A v Nottingham Forest 1–3, xG 1.76, box shots 10, poss 78%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Cherki 4, Foden 2, Guehi 2** · FPL editorial order: Cherki #1, Foden #2, Enzo #3
- Direct free-kick shooters: **Fernández 2** · FPL order: Cherki #1, Foden #2, Enzo #3
- Penalties taken: **—** · FPL order: Haaland #1, Semenyo #2, Doku #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Cherki 2, Fernández 1, Foden 1**
- Corner targets (headed shots from corners): **O&#039;Reilly 2, Guehi 2, Dias 1, Gvardiol 1** · corner shots 23

**Through-ball suppliers (Block P, PL/Opta, season):** Rayan Cherki 8 (1.23/90, percentile 99, 585 min); Phil Foden 6 (1.18/90, percentile 99, 457 min); Jérémy Doku 7 (1.14/90, percentile 99, 553 min); Ayyoub Bouaddi 2 (0.51/90, percentile 91, 352 min); Antoine Semenyo 3 (0.49/90, percentile 90, 553 min); Enzo Fernández 3 (0.39/90, percentile 84, 697 min); Josko Gvardiol 3 (0.34/90, percentile 81, 804 min) · club total 41 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 345 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 8.21, field tilt 80.1, possession 65.7%, box entries 19, direct speed 1.7, SCA 26; GW2: PPDA 7.35, field tilt 77.1, possession 71.9%, box entries 19, direct speed 1.29, SCA 36; GW3: PPDA 5.93, field tilt 71.6, possession 77.2%, box entries 12, direct speed 1.49, SCA 30; GW4: PPDA 13.25, field tilt 29.8, possession 45%, box entries 8, direct speed 1.93, SCA 12; GW5: PPDA 11.58, field tilt 59.3, possession 55.2%, box entries 12, direct speed 1.98, SCA 32; GW6: PPDA 9.48, field tilt 64.7, possession 64.6%, box entries 13, direct speed 1.98, SCA 30; GW7: PPDA 9.75, field tilt 76.8, possession 69.5%, box entries 21, direct speed 1.23, SCA 37; GW8: PPDA 8.32, field tilt 79.6, possession 62.7%, box entries 31, direct speed 1.57, SCA 30; GW9: PPDA 10.12, field tilt 76.5, possession 62%, box entries 27, direct speed 1.89, SCA 41; GW10: PPDA 9.88, field tilt 74.4, possession 77.5%, box entries 16, direct speed 1.53, SCA 24; GW11: PPDA 10.03, field tilt 66.9, possession 58.9%, box entries 18, direct speed 1.92, SCA 29; GW12: PPDA 10.81, field tilt 45.7, possession 44%, box entries 13, direct speed 2.14, SCA 26

**Zone 14 (C13, SofaScore heat-map points, 13 league matches):** for 36.2/match (rank 5 of 20) · conceded 20.4/match (rank 19 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 9.9/match · allowed 4.5/match · PPDA 8.8. Per match for/allowed: GW3 6/2; GW4 2/12; GW5 12/9; GW6 11/3; GW7 12/2; GW8 11/4 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Gianluigi Donnarumma (16, 3/3)
- DEF: Marc Guéhi (15, 3/3), Abdukodir Khusanov (12, 3/3), Matheus Nunes (11, 2/3), Joško Gvardiol (11, 2/3)
- MID: Enzo Fernández (12, 2/3), Ayyoub Bouaddi (11, 3/3), Phil Foden (5, 1/3), Rayan Cherki (5, 0/3), Antoine Semenyo (3, 0/3)
- FWD: Erling Haaland (16, 3/3)
- Contested slots: D Joško Gvardiol 11 v Rúben Dias 10; F Erling Haaland 16 v Iliman Ndiaye 15 · Excluded (FPL flag): Elliot Anderson — Hip injury - 75% chance of playing
- Absent last match (E12, SofaScore list): —
- Substitutions this season (C3): GW10 46' Joško Gvardiol→Nico O'Reilly HALF-TIME; GW11 85' Ayyoub Bouaddi→Enzo Fernández LATE; GW11 78' Nico O'Reilly→Joško Gvardiol TACTICAL; GW11 78' Iliman Ndiaye→Allan TACTICAL; GW11 70' Phil Foden→Rayan Cherki TACTICAL; GW12 77' Iliman Ndiaye→Mateo Kovačić CARD-RISK; GW12 67' Jérémy Doku→Phil Foden TACTICAL; GW12 67' Enzo Fernández→Nico O'Reilly CARD-RISK; GW13 82' Jérémy Doku→Allan GAME-STATE; GW13 82' Enzo Fernández→Nico O'Reilly GAME-STATE; GW13 75' Elliot Anderson→Mateo Kovačić INJURY [ONE SOURCE: SofaScore flag; LiveScore has no sub lines; FPL now flags d — Hip injury - 75% chance of playing]; GW13 62' Iliman Ndiaye→Antoine Semenyo GAME-STATE

### First-choice players and absences (F14) — generated 2026-12-04 10:29 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Gianluigi Donnarumma | start weight 16 | OK | a | — | — |
| CB | Marc Guéhi | start weight 15 | OK | a 100% | Rúben Dias | — |
| CB | Abdukodir Khusanov | start weight 12 | OK | a 100% | Rúben Dias | — |
| xGI #1 | Erling Haaland | xGI 9.98 | OK | a 100% | Rayan Cherki | — |
| xGI #2 | Phil Foden | xGI 4.18 | OK | a 100% | Rayan Cherki | — |
| Penalties #1 (FPL) | Haaland | FPL order | OK | a 100% | Semenyo | — |
| Direct FK #1 (FPL) | Cherki | FPL order | OK | a | Foden | — |
| Corners (observed) | Enzo Fernandez | 33 corners taken | OK | a | Rayan Cherki | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 H Bournemouth: all started · GW2 A Crystal Palace: all started · GW3 H Coventry City: Phil Foden (did not start) · GW4 A Manchester United: Abdukodir Khusanov (did not start) · GW5 H Sunderland: Abdukodir Khusanov (did not start), Phil Foden (ban (red)) · GW6 A Liverpool FC: Abdukodir Khusanov (did not start), Phil Foden (ban (red)) · GW7 H Ipswich Town: Abdukodir Khusanov (did not start) · GW8 A Aston Villa: Phil Foden (did not start) · GW9 H Brighton & Hove Albion: Marc Guéhi (did not start), Phil Foden (did not start) · GW10 A Nottingham Forest: Phil Foden (did not start) · GW11 H Fulham: all started · GW12 A Arsenal: Phil Foden (did not start) · GW13 H Leeds United: Phil Foden (did not start)

### Next fixtures (all competitions)
- Sat 05 Dec 20:00 UTC · Premier League R14 · A v Brentford
- Tue 08 Dec 20:00 UTC · UEFA Champions League R6 · A v FC Barcelona
- Sat 12 Dec 17:30 UTC · Premier League R15 · H v Chelsea
- Tue 15 Dec 20:00 UTC · EFL Cup R27 · H v Bradford City
- Sat 19 Dec 15:00 UTC · Premier League R16 · H v Hull City
- Sat 26 Dec 20:00 UTC · Premier League R17 · A v Newcastle United

### FPL availability flags (players with league minutes this season)
Anderson — Hip injury - 75% chance of playing (75%)
<!-- AUTO:END -->
### Match-log facts (FX-09, one line per league match)
- GW1 H Bournemouth 2–1 · xG 2.25–0.65 · poss 66% · 4-2-3-1 · scorers: Marc Guéhi 84', Joško Gvardiol 90'
- GW2 A Crystal Palace 4–1 · xG 2.21–0.66 · poss 72% · 4-2-3-1 · scorers: Erling Haaland 17', Rayan Cherki 54', Rayan Cherki 59', Erling Haaland 84'
- GW3 H Coventry City 1–0 · xG 2.12–1.37 · poss 78% · 4-2-3-1 · scorers: Erling Haaland 26'
- GW4 A Manchester United 1–0 · xG 1.10–1 · poss 45% · 4-2-3-1 · scorers: Erling Haaland 60'
- GW5 H Sunderland 5–3 · xG 2.82–3.57 · poss 55% · 4-2-3-1 · scorers: Enzo Fernández 9', Rayan Cherki 29', Antoine Semenyo 43', Antoine Semenyo 57', Erling Haaland 81'
- GW6 A Liverpool FC 3–0 · xG 1.28–0.94 · poss 65% · 4-2-3-1 · scorers: Erling Haaland 65', Jérémy Doku 68', Rayan Cherki 78'
- GW7 H Ipswich Town 3–2 · xG 3.35–1.86 · poss 70% · 4-2-3-1 · scorers: Phil Foden 19', Erling Haaland 34', Erling Haaland 69'
- GW8 A Aston Villa 1–2 · xG 1.56–0.61 · poss 64% · 4-2-3-1 · scorers: Erling Haaland 52'
- GW9 H Brighton & Hove Albion 0–1 · xG 1.64–1 · poss 62% · 4-3-3 · scorers: none
- GW10 A Nottingham Forest 1–3 · xG 1.76–1.06 · poss 78% · 4-2-3-1 · scorers: Rayan Cherki 52'
- GW11 H Fulham 1–1 · xG 1.87–0.74 · poss 58% · 4-2-3-1 · scorers: Elliot Anderson 57'
- GW12 A Arsenal 2–2 · xG 1.04–1.95 · poss 44% · 4-2-3-1 · scorers: Erling Haaland 34', Enzo Fernández 48'
- GW13 H Leeds United 2–0 · xG 1.03–0.49 · poss 51% · 4-2-3-1 · scorers: Enzo Fernández 28', Erling Haaland 40'
### Corner takers observed (LiveScore Block L)
- Enzo Fernandez: 33 corners (29 left, 4 right, 7 short)
- Rayan Cherki: 17 corners (6 left, 11 right, 10 short)
- Elliot Anderson: 16 corners (10 left, 6 right, 1 short)
- Phil Foden: 13 corners (3 left, 10 right, 1 short)
- Iliman Ndiaye: 1 corners (0 left, 1 right, 1 short)
