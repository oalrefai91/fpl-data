# Everton — data doc
*Feeder-written (2026-12-29 07:35 UTC); do not edit. Narrative: `profiles/teams/everton.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-29 07:35 UTC)
**Manager:** David Moyes · **Venue:** Hill Dickinson Stadium · **SofaScore:** https://www.sofascore.com/football/team/everton/48 · **FPL code:** EVE
**Table:** 14th, 18 pts (4W 6D 7L, GF 18 GA 25) · Home 12th (3-3-2, 11:10) · Away 16th (1-3-5, 7:15)
**Standing context (F15):** 21 league games left · points v 4th -12, v 5th -10, v 17th (last safe) +4, v 18th +5 · goal difference -7
**Suspension watch (D7, all players of the club):** Johnson — 🟨 2 from a ban (3/5); Tarkowski — 🟨 2 from a ban (3/5); Mykolenko — 🟨 **ONE FROM A BAN** (4/5 before GW19); Grealish — 🟨 **ONE FROM A BAN** (4/5 before GW19); Garner — ⚠ 5/5 yellows — at the threshold, check the ban was served; Armstrong — 🟨 **ONE FROM A BAN** (4/5 before GW19) [FPL]
**Goal timing & game state (F17, 17 league matches):** goals after 75′ — for 4/18 (22%), against 4/25 (16%) · scored first 5, conceded first 11 (65% of matches), goalless 1 · points from losing positions 7 of 36 (12 matches behind at some point) · points from winning positions 14 of 21 (7 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Branthwaite (DEF) 11.3/90, hit 12/16; Garner (MID) 12.1/90, hit 8/16; Tarkowski (DEF) 10.5/90, hit 7/14; Mykolenko (DEF) 7.3/90, hit 5/16; O'Brien (DEF) 9.2/90, hit 4/11; Armstrong (MID) 9.0/90, hit 2/17
**Manager tenure (F13, SofaScore):** David Moyes since 11 Jan 2025 · 82 matches in charge, all competitions (30W 23D 29L) · 17 league matches this season · contract to — · previous club West Ham United · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Liverpool FC — last 4: Nov 2026 Premier League Everton 1–1 Liverpool FC (yellows 2–1, xG 0.71–1.59); Apr 2026 Premier League Everton 1–2 Liverpool FC (yellows 2–0, xG 1.00–1.45); Sep 2025 Premier League Liverpool FC 2–1 Everton (yellows 2–3, xG 0.90–0.70); Apr 2025 Premier League Liverpool FC 1–0 Everton (yellows 2–2, xG 1.47–0.67) · 14 yellows in 4 | v Manchester United — last 4: Sep 2026 Premier League Everton 2–2 Manchester United (yellows 3–3, xG 1.01–0.69); Feb 2026 Premier League Everton 0–1 Manchester United (yellows 2–3, xG 0.63–1.27); Nov 2025 Premier League Manchester United 0–1 Everton (yellows 2–0, reds 0–1, xG 1.71–0.21); Feb 2025 Premier League Everton 2–2 Manchester United (yellows 4–1, xG 1.91–0.41) · 18 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 49.8%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 1.2/match (line height), fast breaks 0.6/match (season), both sides' xG 3.15/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 9 (permanent 7, loan 1, free 0, loan returns 1) · out 12 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 17 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 22.35 | 14 | Big chances against | 42 | 11 |
| xGOT | 19.50 | 17 | Box shots against | 170 | 15 |
| xA | 14.69 | 11 | Corners against | 92 | 15 |
| Shots | 231 | 11 | Crosses faced | 320 | 15 |
| SoT | 73 | 11 | Dribbled past | 110 | 5 |
| Big chances | 49 | 7 | Errors→shot | 10 | 6 |
| Shots in box | 153 | 13 | GK goals prevented | -3.35 | 18 |
| Corners | 91 | 9 | Clearances | 478 | 8 |
| Crosses | 355 | 4 | Tackles | 260 | 11 |
| Fast breaks | 10 | 19 | Interceptions | 147 | 14 |
| FK shots | 6 | 10 | Def. contributions | 981 | 8 |
| Possession % | 46.88 | 14 | Aerial % | 52.70 | 6 |
| Pass % | 82.44 | 10 | Duel % | 52.33 | 2 |
| Long balls | 484 | 15 | Fouls | 151 | 1 |
| Dribbles | 100 | 17 | Yellows | 34 | 8 |
| Shots against | 266 | 15 | Km covered | 1920 | 19 |
| SoT against | 76 | 12 | Sprints | 1771 | 18 |
Per match: xG 1.31 · xGOT 1.15 · shots 13.6 · shots against 15.6 · big chances 2.9 for / 2.5 against · corners 5.4 / 5.4 · crosses 20.9 / 18.8 · possession 46.9%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12 | H | Liverpool FC | 1–1 | 0.71/— | 1.59/— | 36 | 14/21 | 4/3 | 7/11 | 5/7 | 1/1 | 5/9 | 17/2 v 30/7 | 2/2 |
| 13 | A | Aston Villa | 1–2 | 2.06/— | 1.66/— | 44 | 14/14 | 3/4 | 11/10 | 4/5 | 4/2 | 6/9 | 23/4 v 22/2 | 1/1 |
| 14 | H | Fulham | 2–2 | 2.57/— | 1.63/— | 49 | 20/15 | 6/6 | 11/10 | 10/5 | 4/2 | 11/5 | 37/8 v 13/5 | 0/0 |
| 15 | A | Brighton & Hove Albion | 1–2 | 0.73/— | 2.05/— | 54 | 13/18 | 3/6 | 5/14 | 8/4 | 1/2 | 6/1 | 25/5 v 18/4 | 1/1 |
| 16 | A | Nottingham Forest | 1–2 | 0.81/— | 2.67/— | 53 | 8/18 | 3/5 | 5/13 | 2/7 | 3/5 | 3/4 | 17/2 v 14/4 | 1/1 |
| 17 | H | Sunderland | 0–2 | 1.41/— | 1.04/— | 63 | 18/11 | 2/5 | 11/5 | 5/4 | 2/1 | 11/4 | 40/12 v 13/2 | 2/4 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12 | H | Liverpool FC | 1–1 | 4-2-3-1 | 13/8 | 2/1 | 0/0 | 326/581 | 34/71 | Tarkowski (ban (red)) | Gakpo (Muscle Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury; doubtful) | Michael Oliver |
| 13 | A | Aston Villa | 1–2 | 4-2-3-1 | 9/9 | 4/3 | 0/0 | 357/473 | 42/55 | Tarkowski (ban (red)), Nørgaard (Achilles Tendon Injury) | Onana (Cruciate Ligament Injury), Ruggeri (Hamstring Injury) | Thomas Bramall |
| 14 | H | Fulham | 2–2 | 4-2-3-1 | 5/12 | 1/2 | 0/0 | 445/488 | 58/34 | Tarkowski (ban (red)), Nørgaard (Achilles Tendon Injury) | Lecomte (Achilles Tendon Injury), Rowe (Hip Injury), Bobb (Groin Injury), Andersen (Knock Injury; doubtful) | Samuel Barrott |
| 15 | A | Brighton & Hove Albion | 1–2 | 4-2-3-1 | 9/12 | 2/2 | 0/0 | 504/424 | 62/62 | Nørgaard (Achilles Tendon Injury) | Andrés (ban (yellows)), Mitoma (Hamstring Injury), Dunk (Knock Injury), Yalcouyé (Appendicitis), Tzimas (Cruciate Ligament Injury) | Darren England |
| 16 | A | Nottingham Forest | 1–2 | 4-2-3-1 | 12/15 | 3/2 | 0/0 | 472/415 | 48/53 | — | Murillo (ban (yellows)), Wood (Hamstring Injury), McAtee (Physical Discomfort), Domínguez (Knock Injury), Savona (Knee Injury) | Samuel Barrott |
| 17 | H | Sunderland | 0–2 | 4-2-3-1 | 10/8 | 3/2 | 0/0 | 519/315 | 59/49 | Garner (ban (yellows)), Nørgaard (Achilles Tendon Injury) | Browne (Ankle Injury), Brobbey (Thigh Injury), Talbi (Hamstring Injury), Xhaka (Muscle Injury), Mundle (Knee Injury), Rigg (Physical Discomfort; doubtful) | Tony Harrington |
Per match: fouls 8.9 / 11.5 · yellows 2.00 / 2.00 · reds 1 / 2 (season) · offsides forced 0.8, committed 1.7 · crosses attempted 20.9 / faced 18.8. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (8): xG 1.36 for / 1.38 against per match · Away (9): xG 1.27 / 1.82. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW17 H v Sunderland 0–2 (Sat 26 Dec 15:00 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Jordan Pickford | G | 90 | 6.6 | 0.00 | 0.00 | 0 | 0 | 1 | 0 | 48 |
| Merlin Röhl | D | 45 | 6.2 | 0.00 | 0.01 | 0 | 0 | 4 | 0 | 35 |
| James Tarkowski | D | 90 | 6.2 | 0.05 | 0.01 | 0 | 2 | 8 | 0 | 69 |
| Jarrad Branthwaite | D | 90 | 7.4 | 0.21 | 0.03 | 1 | 1 | 12 | 0 | 94 |
| Vitaliy Mykolenko | D | 90 | 6.6 | 0.08 | 0.20 | 1 | 2 | 5 | 9 | 91 |
| Harrison Armstrong | M | 90 | 6.6 | 0.06 | 0.03 | 0 | 1 | 2 | 3 | 69 |
| Hayden Hackney | M | 76 | 6.5 | 0.00 | 0.04 | 0 | 0 | 3 | 2 | 58 |
| Tyler Dibling | M | 45 | 6.7 | 0.02 | 0.12 | 1 | 1 | 1 | 1 | 31 |
| Kiernan Dewsbury-Hall | M | 90 | 7.9 | 0.04 | 0.89 | 5 | 1 | 2 | 11 | 73 |
| Jack Grealish | M | 90 | 7.2 | 0.13 | 0.07 | 0 | 3 | 2 | 7 | 66 |
| Thierno Barry | F | 90 | 5.8 | 0.65 | 0.01 | 1 | 3 | 0 | 0 | 13 |
Subs used: Jake O'Brien (45'), Tyrique George (45'), Carlos Alcaraz (14')
Goals: 41' Nilson Angulo (assist Luke O'Nien) [opp]; 70' Noah Sadiki (assist Timur Tuterov) [opp]
Substitutions (own): 46' Tyrique George for Tyler Dibling; 46' Jake O'Brien for Merlin Röhl; 76' Carlos Alcaraz for Hayden Hackney
Cards: 31' Jack Grealish (yellow, own); 37' Nilson Angulo (yellow, opp); 58' Trai Hume (yellow, opp); 62' Jake O'Brien (yellow, own); 90' James Tarkowski (yellow, own)
**Baseline XI change vs GW16 (4-2-3-1 → 4-2-3-1):** in — Harrison Armstrong, Jack Grealish; out — James Garner, Tyrique George.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 12 | H Liverpool FC | 5' | AGAINST | Dominik Szoboszlai | Florian Wirtz | [no Understat] | — |
| 12 | H Liverpool FC | 25' | FOR | Jeremie Frimpong | — | own goal | — |
| 13 | A Aston Villa | 7' | FOR | Jake O'Brien | Thierno Barry | [no Understat] | — |
| 13 | A Aston Villa | 60' | AGAINST | João Gomes | — | [no Understat] | — |
| 13 | A Aston Villa | 75' | AGAINST | Brian Madjo | Emiliano Buendía | [no Understat] | — |
| 14 | H Fulham | 19' | FOR | Thierno Barry | — | [no Understat] | — |
| 14 | H Fulham | 22' | AGAINST | Hugo Larsson | Rodrigo Muniz | [no Understat] | — |
| 14 | H Fulham | 68' | FOR | Kiernan Dewsbury-Hall | — | [no Understat] | — |
| 14 | H Fulham | 82' | AGAINST | Kenny Tete | Shea Charles | [no Understat] | — |
| 15 | A Brighton & Hove Albion | 21' | AGAINST | Pascal Groß | Diego Gómez | [no Understat] | — |
| 15 | A Brighton & Hove Albion | 61' | AGAINST | Charalampos Kostoulas | Diego Gómez | [no Understat] | — |
| 15 | A Brighton & Hove Albion | 72' | FOR | Tyler Dibling | Merlin Röhl | [no Understat] | — |
| 16 | A Nottingham Forest | 42' | AGAINST | Dan Ndoye | Nikola Milenković | [no Understat] | — |
| 16 | A Nottingham Forest | 60' | AGAINST | Liam Delap | Ibrahim Sangaré | [no Understat] | — |
| 16 | A Nottingham Forest | 75' | FOR | Harrison Armstrong | James Garner | [no Understat] | — |
| 17 | H Sunderland | 41' | AGAINST | Nilson Angulo | Luke O'Nien | [no Understat] | — |
| 17 | H Sunderland | 70' | AGAINST | Noah Sadiki | Timur Tuterov | [no Understat] | — |
Scored 18: [no Understat] 9, open play 5, corner 2, set piece 1, own goal 1 · Conceded 25: [no Understat] 16, open play 6, [unmatched] 2, set piece 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW15 AG v Brighton & Hove Albion 21' Pascal Groß (assist Diego Gómez): — no commentary line — · before: 20' Foul by Jarrad Branthwaite (Everton). ‹ 20' Charalampos Kostoulas (Brighton and Hove Albion) wins a free kick on the left wing. ‹ 18' Offside, Brighton and Hove Albion. Charalampos Kostoulas is caught offside.
- GW15 AG v Brighton & Hove Albion 61' Charalampos Kostoulas (assist Diego Gómez): — no commentary line — · before: 59' Jack Grealish (Everton) wins a free kick in the attacking half. ‹ 59' Foul by Mats Wieffer (Brighton and Hove Albion). ‹ 59' Mats Wieffer (Brighton and Hove Albion) is shown the yellow card for a bad foul.
- GW15 FOR v Brighton & Hove Albion 72' Tyler Dibling (assist Merlin Röhl): — no commentary line — · before: 68' Attempt blocked. Charly Alcaraz (Everton) right footed shot from outside the box is blocked ‹ 67' Attempt missed. Maxim De Cuyper (Brighton and Hove Albion) left footed shot from the right  ‹ 63' Substitution, Everton. Tyrique George replaces Jack Grealish.
- GW16 AG v Nottingham Forest 42' Dan Ndoye (assist Nikola Milenkovic): — no commentary line — · before: 41' Attempt missed. Jair Cunha (Nottingham Forest) left footed shot from the centre of the box  ‹ 41' Foul by Thierno Barry (Everton). ‹ 41' Nikola Milenkovic (Nottingham Forest) wins a free kick in the defensive half.
- GW16 AG v Nottingham Forest 60' Liam Delap (assist Ibrahim Sangaré): — no commentary line — · before: 57' Attempt saved. Morgan Gibbs-White (Nottingham Forest) right footed shot from outside the bo ‹ 56' Jordan Pickford (Everton) wins a free kick in the defensive half. ‹ 56' Foul by Nikola Milenkovic (Nottingham Forest).
- GW16 FOR v Nottingham Forest 75' Harrison Armstrong (assist James Garner): — no commentary line — · before: 74' Corner, Everton. Conceded by Luca Netz. ‹ 69' Attempt blocked. Kiernan Dewsbury-Hall (Everton) left footed shot from outside the box is b ‹ 68' Thierno Barry (Everton) wins a free kick in the attacking half.
- GW17 AG v Sunderland 41' Nilson Angulo (assist Luke O'Nien): — no commentary line — · before: 39' Nilson Angulo (Sunderland) wins a free kick in the defensive half. ‹ 39' Foul by Merlin Röhl (Everton). ‹ 37' Offside, Everton. Thierno Barry is caught offside.
- GW17 AG v Sunderland 70' Noah Sadiki (assist Tymur Tutierov): — no commentary line — · before: 69' Corner, Everton. Conceded by Reinildo Mandava. ‹ 67' Attempt missed. Jack Grealish (Everton) header from the centre of the box is close, but mis ‹ 64' Attempt missed. Vitalii Mykolenko (Everton) left footed shot from the left side of the box 

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW12 H v Liverpool FC 5' Dominik Szoboszlai: no structured culprit — reports only
- GW13 A v Aston Villa 60' João Gomes: no structured culprit — reports only
- GW13 A v Aston Villa 75' Brian Madjo: no structured culprit — reports only
  · GW13 other flags: Jake O'Brien clearanceOffLine 1
- GW14 H v Fulham 22' Hugo Larsson: no structured culprit — reports only
- GW14 H v Fulham 82' Kenny Tete: no structured culprit — reports only
  · GW14 other flags: Hayden Hackney errorLeadToAShot 1
- GW15 A v Brighton & Hove Albion 21' Pascal Groß: no structured culprit — reports only
- GW15 A v Brighton & Hove Albion 61' Charalampos Kostoulas: no structured culprit — reports only
- GW16 A v Nottingham Forest 42' Dan Ndoye: no structured culprit — reports only
- GW16 A v Nottingham Forest 60' Liam Delap: no structured culprit — reports only
- GW17 H v Sunderland 41' Nilson Angulo: Thierno Barry [DERIVED — LiveScore: '). 37' Offside, Everton. Thierno Barry is caught offside.']
- GW17 H v Sunderland 70' Noah Sadiki: no structured culprit — reports only
  · GW17 other flags: Hayden Hackney errorLeadToAShot 2; Merlin Röhl errorLeadToAShot 1

### xG by situation (E5, Understat, 8 matches: GW1, 2, 3, 4, 5, 6, 7, 8)
| Situation | Shots for | xG for | Goals for | Shots against | xG against | Goals against |
|---|---|---|---|---|---|---|
| open play | 83 | 9.71 | 5 | 90 | 9.53 | 7 |
| corner | 15 | 2.06 | 2 | 20 | 2.56 | 1 |
| set piece | 9 | 0.77 | 1 | 5 | 0.51 | 1 |
| direct FK | 2 | 0.10 | 0 | 1 | 0.06 | 0 |
Totals per match: xG 1.58 (npxG 1.58) for, xGA 1.58 (np 1.58) against · dead-ball share of xG 23% for, 25% against · penalties won 0, conceded 0 (E9; includes missed).

**Corner shot zones (E6, Understat; lane from the attacking team's view, side of delivery not published):** for — 15 shots, xG 2.06, 2 goals, headed 5: 6-yard box, central 2 shots, xG 0.91, 1 goals; 6-yard box, right 1 shots, xG 0.31, 0 goals; penalty area, central 2 shots, xG 0.29, 0 goals · against — 20 shots conceded, xG 2.56, 1 goals, headed 9: 6-yard box, central 10 shots, xG 2.33, 1 goals; outside box, central 3 shots, xG 0.07, 0 goals; penalty area, central 1 shots, xG 0.05, 0 goals. Delivery type (in/out-swinging) and first-contact winner are video items — see the narrative Set pieces block.

**Set-piece defending (F10, 8 league matches):** corners faced 48 · corner shots conceded 20 (headed 9), xG 2.56, goals 1 · xG per corner faced 0.053 (rank 7 of 20, 1 = weakest) · weak zone: six-yard box (2.33 xG, 91% of theirs v 65% league) · signal: **neutral** [DERIVED] · scheme: not recorded  (claude/set-piece-takers.md)

**Corners (E10 data layer):** observed takers GW1–17 [CONFIRMED — LiveScore Block L, 46 corners; side L/R as LiveScore records it; foot from SofaScore]: James Garner 22 (18L/4R, 4 short, right foot); Kiernan Dewsbury-Hall 20 (0L/20R, 4 short, left foot); Hayden Hackney 4 (4L/0R, right foot). First contact on corners that ended in a shot (Understat) — for: Kiernan Dewsbury-Hall 5 (1 headed) — 1 goal, Thierno Barry 2 (2 headed), Jarrad Branthwaite 2 (1 headed), Tyrique George 2, Michael Keane 1 (1 headed) · against (who beat them): Evanilson 2 (2 headed), Ezri Konsa Ngoyo 2 (1 headed) — 1 goal, António Silva 1 (1 headed), Nobel Mendy 1 (1 headed), Maxence Lacroix 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 38.8 (rank 16 of 20, 1 = highest line) · block length 22.5 (rank 15, 1 = most compact) · width 67.3. Per match: GW12 H v Liverpool FC 4-2-3-1: back line 34, front 62, length 28, width 60 (36% poss); GW13 A v Aston Villa 4-2-3-1: back line 38, front 66, length 28, width 75 (44% poss); GW14 H v Fulham 4-2-3-1: back line 45, front 66, length 22, width 68 (49% poss); GW15 A v Brighton & Hove Albion 4-2-3-1: back line 42, front 56, length 14, width 70 (54% poss); GW16 A v Nottingham Forest 4-2-3-1: back line 37, front 61, length 24, width 68 (53% poss); GW17 H v Sunderland 4-2-3-1: back line 45, front 79, length 34, width 72 (63% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 1.49/match and 1.0 pts/match v 1.28 and 1.1 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW5 H v Ipswich Town 1–0, xG 2.24, box shots 13, poss 52%; GW16 A v Nottingham Forest 1–2, xG 0.81, box shots 5, poss 53%; GW17 H v Sunderland 0–2, xG 1.41, box shots 11, poss 63%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Grealish 2, Garner 2, George 1** · FPL editorial order: Garner #1, Dewsbury-Hall #2
- Direct free-kick shooters: **Garner 2** · FPL order: Garner #1
- Penalties taken: **—** · FPL order: Barry #1, Garner #2
- Set-piece deliverers (assisted 'SetPiece' shots): **Dewsbury-Hall 2, Tarkowski 2, Garner 2**
- Corner targets (headed shots from corners): **Barry 2, Branthwaite 1, Keane 1, Dewsbury-Hall 1** · corner shots 15
- **DISAGREEMENT:** observed corner taker Jack Grealish (2) v FPL #1 Garner — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Kiernan Dewsbury-Hall 7 (0.42/90, percentile 87, 1502 min) · club total 19 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 374 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 13.7, field tilt 51.2, possession 42.9%, box entries 13, direct speed 1.9, SCA 27; GW2: PPDA 9.03, field tilt 47.4, possession 41.8%, box entries 9, direct speed 3.55, SCA 25; GW3: PPDA 13.19, field tilt 59.2, possession 45.8%, box entries 12, direct speed 2.06, SCA 36; GW4: PPDA 17.73, field tilt 30.5, possession 38%, box entries 8, direct speed 2.27, SCA 23; GW5: PPDA 12.58, field tilt 59.9, possession 51.8%, box entries 14, direct speed 2.09, SCA 41; GW6: PPDA 9.08, field tilt 61.6, possession 64.7%, box entries 18, direct speed 2.34, SCA 27; GW7: PPDA 18.42, field tilt 51.1, possession 47.5%, box entries 10, direct speed 2.39, SCA 10; GW8: PPDA 14.5, field tilt 34.9, possession 41.6%, box entries 7, direct speed 1.97, SCA 14; GW9: PPDA 14.36, field tilt 50.6, possession 48.4%, box entries 13, direct speed 2.27, SCA 32; GW10: PPDA 11.17, field tilt 48.6, possession 49.5%, box entries 12, direct speed 2.26, SCA 28; GW11: PPDA 28.16, field tilt 13.7, possession 27.9%, box entries 1, direct speed 2.93, SCA 7; GW12: PPDA 13.59, field tilt 37, possession 36.4%, box entries 10, direct speed 2.55, SCA 27; GW13: PPDA 10.65, field tilt 41.2, possession 44.1%, box entries 13, direct speed 2.5, SCA 27; GW14: PPDA 17.82, field tilt 62.5, possession 49.5%, box entries 13, direct speed 1.88, SCA 39; GW15: PPDA 10.06, field tilt 58.3, possession 54.5%, box entries 9, direct speed 2.3, SCA 24; GW16: PPDA 16.72, field tilt 43.6, possession 53%, box entries 7, direct speed 2.1, SCA 15; GW17: PPDA 11.67, field tilt 68.5, possession 62%, box entries 14, direct speed 2.16, SCA 34

**Zone 14 (C13, SofaScore heat-map points, 17 league matches):** for 25.8/match (rank 14 of 20) · conceded 38.1/match (rank 2 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 6.4/match · allowed 8.6/match · PPDA 14.8. Per match for/allowed: GW3 7/7; GW4 8/7; GW5 7/5; GW6 8/10; GW7 3/6; GW8 4/18 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Jordan Pickford (16, 3/3)
- DEF: Vitaliy Mykolenko (16, 3/3), Merlin Röhl (15, 3/3), Jarrad Branthwaite (15, 3/3), James Tarkowski (13, 3/3)
- MID: Kiernan Dewsbury-Hall (16, 3/3), James Garner (13, 2/3), Hayden Hackney (12, 3/3), Harrison Armstrong (7, 1/3), Tyrique George (7, 1/3)
- FWD: Thierno Barry (16, 3/3)
- Contested slots: none · Excluded (FPL flag): Jack Grealish — Ineligible to face parent club - Expected back 1 Jan
- Absent last match (E12, SofaScore list): Garner (ban (yellows)), Nørgaard (Achilles Tendon Injury)
- Substitutions this season (C3): GW14 86' Tyler Dibling→Tyrique George CARD-RISK; GW15 88' Merlin Röhl→Brennan Johnson LATE; GW15 63' Thierno Barry→Carlos Alcaraz CHASING; GW15 63' Hayden Hackney→Harrison Armstrong CHASING; GW15 63' Jack Grealish→Tyrique George CARD-RISK; GW16 84' Vitaliy Mykolenko→Brennan Johnson CHASING; GW16 46' Merlin Röhl→Jake O'Brien HALF-TIME; GW16 46' Hayden Hackney→Harrison Armstrong HALF-TIME; GW16 46' Tyler Dibling→Jack Grealish HALF-TIME; GW17 76' Hayden Hackney→Carlos Alcaraz CHASING; GW17 46' Tyler Dibling→Tyrique George HALF-TIME; GW17 46' Merlin Röhl→Jake O'Brien HALF-TIME

### First-choice players and absences (F14) — generated 2026-12-29 07:35 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Jordan Pickford | start weight 16 | OK | a | — | — |
| CB | Jarrad Branthwaite | start weight 15 | OK | a 100% | Michael Keane | — |
| CB | James Tarkowski | start weight 13 | OK | a 100% | Michael Keane | — |
| xGI #1 | Thierno Barry | xGI 10.53 | OK | a | James Garner | — |
| xGI #2 | Kiernan Dewsbury-Hall | xGI 5.93 | OK | a | James Garner | — |
| Penalties #1 (FPL) | Barry | FPL order | OK | a | Garner | — |
| Direct FK #1 (FPL) | Garner | FPL order | OK | a 100% | — | — |
| Corners (observed) | James Garner | 22 corners taken | OK | a 100% | Kiernan Dewsbury-Hall | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 H Crystal Palace: all started · GW2 A Bournemouth: all started · GW3 H Manchester United: all started · GW4 A Tottenham Hotspur: all started · GW5 H Ipswich Town: all started · GW6 A Hull City: all started · GW7 H Chelsea: all started · GW8 A Arsenal: Jarrad Branthwaite (did not start) · GW9 A Newcastle United: all started · GW10 H Coventry City: all started · GW11 A Brentford: all started · GW12 H Liverpool FC: James Tarkowski (ban (red)) · GW13 A Aston Villa: James Tarkowski (ban (red)) · GW14 H Fulham: James Tarkowski (ban (red)) · GW15 A Brighton & Hove Albion: all started · GW16 A Nottingham Forest: all started · GW17 H Sunderland: all started

### Next fixtures (all competitions)
- Tue 29 Dec 20:15 UTC · Premier League R18 · H v Manchester City
- Fri 01 Jan 20:00 UTC · Premier League R19 · A v Leeds United
- Tue 05 Jan 19:30 UTC · Premier League R20 · H v Aston Villa
- Fri 08 Jan 19:30 UTC · FA Cup R3 · A v Wolverhampton
- Tue 12 Jan 20:00 UTC · EFL Cup R28 · H v Manchester City
- Sat 16 Jan 12:30 UTC · Premier League R21 · A v Coventry City

### FPL availability flags (players with league minutes this season)
Nørgaard — Achilles injury - Unknown return date (0%); Grealish — Ineligible to face parent club - Expected back 1 Jan (0%); Beto — Has joined Fiorentina permanently (0%)
<!-- AUTO:END -->
### Match-log facts (FX-09, one line per league match)
- GW1 H Crystal Palace 2–0 · xG 1.12–1.96 · poss 42% · 4-2-3-1 · scorers: Kiernan Dewsbury-Hall 42', Thierno Barry 53'
- GW2 A Bournemouth 1–1 · xG 1.84–2.16 · poss 41% · 4-2-3-1 · scorers: James Tarkowski 90'
- GW3 H Manchester United 2–2 · xG 1.01–0.69 · poss 45% · 4-2-3-1 · scorers: Tyrique George 83', Ainsley Maitland-Niles 90'
- GW4 A Tottenham Hotspur 0–0 · xG 1.11–0.69 · poss 38% · 4-1-4-1 · scorers: none
- GW5 H Ipswich Town 1–0 · xG 2.24–1.44 · poss 52% · 4-2-3-1 · scorers: Thierno Barry 11'
- GW6 A Hull City 2–2 · xG 1.68–1.33 · poss 65% · 4-2-3-1 · scorers: Kiernan Dewsbury-Hall 55', Thierno Barry 68'
- GW7 H Chelsea 0–2 · xG 0.43–1.47 · poss 47% · 4-2-3-1 · scorers: none
- GW8 A Arsenal 0–2 · xG 0.63–1.96 · poss 42% · 4-2-3-1 · scorers: none
- GW9 A Newcastle United 1–0 · xG 2.34–1.29 · poss 48% · 4-2-3-1 · scorers: Thierno Barry 49'
- GW10 H Coventry City 3–1 · xG 1.43–1.21 · poss 50% · 4-2-3-1 · scorers: Thierno Barry 56', Thierno Barry 61', Kiernan Dewsbury-Hall 81'
- GW11 A Brentford 0–4 · xG 0.23–2.57 · poss 28% · 4-2-3-1 · scorers: none
- GW12 H Liverpool FC 1–1 · xG 0.71–1.59 · poss 36% · 4-2-3-1 · scorers: Jeremie Frimpong 25'
- GW13 A Aston Villa 1–2 · xG 2.06–1.66 · poss 44% · 4-2-3-1 · scorers: Jake O'Brien 7'
- GW14 H Fulham 2–2 · xG 2.57–1.63 · poss 49% · 4-2-3-1 · scorers: Thierno Barry 19', Kiernan Dewsbury-Hall 68'
- GW15 A Brighton & Hove Albion 1–2 · xG 0.73–2.05 · poss 54% · 4-2-3-1 · scorers: Tyler Dibling 72'
- GW16 A Nottingham Forest 1–2 · xG 0.81–2.67 · poss 53% · 4-2-3-1 · scorers: Harrison Armstrong 75'
- GW17 H Sunderland 0–2 · xG 1.41–1.04 · poss 63% · 4-2-3-1 · scorers: none
### Corner takers observed (LiveScore Block L)
- James Garner: 22 corners (18 left, 4 right, 4 short)
- Kiernan Dewsbury-Hall: 20 corners (0 left, 20 right, 4 short)
- Hayden Hackney: 4 corners (4 left, 0 right)
