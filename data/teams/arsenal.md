# Arsenal — data doc
*Feeder-written (2026-12-29 07:35 UTC); do not edit. Narrative: `profiles/teams/arsenal.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-29 07:35 UTC)
**Manager:** Mikel Arteta · **Venue:** Emirates Stadium · **SofaScore:** https://www.sofascore.com/football/team/arsenal/42 · **FPL code:** ARS
**Table:** 1st, 38 pts (11W 5D 1L, GF 29 GA 15) · Home 1st (7-1-0, 19:7) · Away 2nd (4-4-1, 10:8)
**Standing context (F15):** 21 league games left · points v 4th +8, v 5th +10, v 17th (last safe) +24, v 18th +25 · goal difference +14
**Suspension watch (D7, all players of the club):** Gabriel — 🟨 2 from a ban (3/5); Madueke — 🟨 2 from a ban (3/5); Tzolis — 🟨 2 from a ban (3/5) [FPL]
**Goal timing & game state (F17, 17 league matches):** goals after 75′ — for 4/29 (14%), against 2/15 (13%) · scored first 12, conceded first 5 (29% of matches), goalless 0 · points from losing positions 9 of 18 (6 matches behind at some point) · points from winning positions 36 of 42 (14 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Gabriel (DEF) 8.4/90, hit 5/17; Konsa (DEF) 7.7/90, hit 5/13; Rice (MID) 8.9/90, hit 3/16; Saliba (DEF) 9.3/90, hit 2/3; Bruno G. (MID) 9.6/90, hit 1/14
**Manager tenure (F13, SofaScore):** Mikel Arteta since 22 Dec 2019 · 378 matches in charge, all competitions (233W 67D 78L) · 17 league matches this season · contract to 30 Jun 2030 · previous club — · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Tottenham Hotspur — last 4: Dec 2026 Premier League Tottenham Hotspur 1–1 Arsenal (yellows 2–1, xG 1.51–0.92); Feb 2026 Premier League Tottenham Hotspur 1–4 Arsenal (yellows 2–1, xG 0.70–2.07); Nov 2025 Premier League Arsenal 4–1 Tottenham Hotspur (yellows 1–3, xG 1.93–0.07); Jan 2025 Premier League Arsenal 2–1 Tottenham Hotspur (yellows 3–1, xG 1.45–0.78) · 14 yellows in 4 | v Chelsea — last 4: Sep 2026 Premier League Arsenal 2–1 Chelsea (yellows 2–4, xG 2.05–0.39); Mar 2026 Premier League Arsenal 2–1 Chelsea (yellows 1–5, reds 0–1, xG 1.09–1.07); Feb 2026 EFL Cup Arsenal 1–0 Chelsea (yellows 0–3, xG 1.14–1.02); Jan 2026 EFL Cup Chelsea 2–3 Arsenal (yellows 4–4, xG 0.85–2.58) · 23 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 55.8%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 1.5/match (line height), fast breaks 1.1/match (season), both sides' xG 3.51/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 11 (permanent 6, loan 0, free 0, loan returns 5) · out 12 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 17 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 29.65 | 6 | Big chances against | 28 | 1 |
| xGOT | 30.67 | 3 | Box shots against | 131 | 5 |
| xA | 22.83 | 2 | Corners against | 70 | 4 |
| Shots | 224 | 12 | Crosses faced | 262 | 6 |
| SoT | 88 | 6 | Dribbled past | 93 | 1 |
| Big chances | 52 | 4 | Errors→shot | 18 | 18 |
| Shots in box | 162 | 8 | GK goals prevented | 0.50 | 9 |
| Corners | 89 | 10 | Clearances | 370 | 16 |
| Crosses | 276 | 16 | Tackles | 223 | 19 |
| Fast breaks | 18 | 14 | Interceptions | 121 | 20 |
| FK shots | 3 | 16 | Def. contributions | 775 | 19 |
| Possession % | 58.76 | 4 | Aerial % | 50.74 | 10 |
| Pass % | 85.71 | 3 | Duel % | 52.40 | 1 |
| Long balls | 452 | 19 | Fouls | 176 | 3 |
| Dribbles | 112 | 12 | Yellows | 29 | 4 |
| Shots against | 203 | 5 | Km covered | 2046 | 1 |
| SoT against | 52 | 1 | Sprints | 1881 | 10 |
Per match: xG 1.74 · xGOT 1.80 · shots 13.2 · shots against 11.9 · big chances 3.1 for / 1.6 against · corners 5.2 / 4.1 · crosses 16.2 / 15.4 · possession 58.8%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12 | H | Manchester City | 2–2 | 1.95/— | 1.04/— | 56 | 13/15 | 5/5 | 11/10 | 3/6 | 6/1 | 6/3 | 15/4 v 12/5 | 0/3 |
| 13 | A | Brentford | 1–1 | 2.90/— | 1.41/— | 50 | 17/13 | 6/4 | 13/10 | 6/2 | 4/2 | 3/3 | 8/3 v 21/3 | 2/1 |
| 14 | A | Tottenham Hotspur | 1–1 | 0.92/— | 1.51/— | 60 | 10/13 | 4/4 | 7/8 | 2/4 | 2/3 | 3/3 | 17/5 v 11/3 | 2/4 |
| 15 | H | Bournemouth | 4–1 | 3.71/— | 1.72/— | 54 | 13/18 | 8/3 | 11/13 | 3/3 | 5/2 | 5/6 | 14/3 v 18/8 | 0/2 |
| 16 | H | Manchester United | 3–2 | 1.19/— | 2.84/— | 49 | 11/16 | 6/6 | 10/14 | 3/6 | 3/4 | 4/6 | 11/5 v 14/4 | 2/1 |
| 17 | A | Crystal Palace | 1–1 | 1.33/— | 0.55/— | 66 | 9/6 | 7/1 | 7/4 | 0/4 | 4/1 | 9/1 | 26/3 v 5/1 | 3/2 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12 | H | Manchester City | 2–2 | 4-2-3-1 | 18/14 | 4/4 | 0/0 | 467/373 | 62/48 | Zubimendi (Hamstring Injury), Rice (Lack of Fitness; doubtful) | Semenyo (Leg Injury), Cherki (Lack of Fitness; doubtful) | John Brooks |
| 13 | A | Brentford | 1–1 | 4-2-3-1 | 11/8 | 2/1 | 0/0 | 442/439 | 51/63 | Zubimendi (Hamstring Injury) | Thiago (ban (red)), Hickey (Hamstring Injury), Wilson (Foot Injury), Furo (Knee Surgery), Collins (Knee Injury), Henry (Muscle Injury) | Samuel Barrott |
| 14 | A | Tottenham Hotspur | 1–1 | 4-2-3-1 | 12/16 | 1/2 | 0/0 | 535/348 | 49/54 | Zubimendi (Hamstring Injury) | Tel (Hamstring Injury), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury) | Michael Oliver |
| 15 | H | Bournemouth | 4–1 | 4-2-3-1 | 6/12 | 0/1 | 0/0 | 497/422 | 55/59 | Saka (Muscle Injury) | Tóth (Hamstring Injury), Sánchez (Ankle Injury), Araujo (Thigh Injury) | Andy Madley |
| 16 | H | Manchester United | 3–2 | 4-2-3-1 | 11/12 | 2/4 | 0/0 | 484/516 | 49/63 | Saka (Muscle Injury) | Šeško (Leg Injury), Baleba (Hamstring Injury), Yoro (Hamstring Injury), Ugarte (Cruciate Ligament Injury), Martínez (Knock Injury; doubtful), Ligt (Knock Injury; doubtful) | Jarred Gillett |
| 17 | A | Crystal Palace | 1–1 | 4-3-3 | 13/14 | 3/2 | 0/0 | 575/302 | 76/50 | Lewis-Skelly (Back Injury; doubtful) | Chilwell (Calf Injury), Riad (Knee Injury), Doucouré (Knock Injury), Ahanor (Hamstring Injury), Sarr (Groin Injury), Mateta (Hamstring Injury), Timber (Ankle Injury) | Paul Tierney |
Per match: fouls 10.4 / 14.9 · yellows 1.71 / 3.06 · reds 0 / 1 (season) · offsides forced 1.4, committed 3.0 · crosses attempted 16.2 / faced 15.4. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (8): xG 2.05 for / 0.97 against per match · Away (9): xG 1.48 / 1.17. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW17 A v Crystal Palace 1–1 (Sun 27 Dec 19:00 UTC) — formation 4-3-3
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| David Raya | G | 90 | 6.5 | 0.00 | 0.00 | 0 | 0 | 0 | 0 | 33 |
| Ben White | D | 56 | 6.8 | 0.02 | 0.02 | 1 | 1 | 5 | 2 | 54 |
| William Saliba | D | 90 | 7.6 | 0.00 | 0.01 | 0 | 0 | 10 | 0 | 80 |
| Gabriel Magalhães | D | 90 | 6.8 | 0.00 | 0.02 | 0 | 0 | 8 | 0 | 80 |
| Riccardo Calafiori | D | 56 | 6.9 | 0.00 | 0.13 | 0 | 0 | 1 | 1 | 36 |
| Martin Ødegaard | M | 90 | 7.9 | 0.00 | 0.39 | 2 | 0 | 0 | 6 | 102 |
| Declan Rice | M | 90 | 6.9 | 0.02 | 0.03 | 1 | 1 | 0 | 9 | 106 |
| Mikel Merino | M | 90 | 7.2 | 0.00 | 0.21 | 1 | 0 | 7 | 0 | 61 |
| Max Dowman | F | 57 | 6.7 | 0.54 | 0.01 | 0 | 2 | 4 | 0 | 31 |
| Kai Havertz | F | 86 | 7.5 | 0.55 | 0.03 | 0 | 3 | 1 | 0 | 32 |
| Christos Tzolis | F | 70 | 6.9 | 0.06 | 0.05 | 0 | 1 | 2 | 2 | 46 |
Subs used: Piero Hincapié (34'), Jurriën Timber (34'), Noni Madueke (33'), Eberechi Eze (20'), Viktor Gyökeres (10')
Goals: 71' Kai Havertz (assist Martin Ødegaard) [own]; 80' Axel Disasi (assist Daichi Kamada) [opp]
Substitutions (own): 56' Piero Hincapié for Riccardo Calafiori; 56' Jurriën Timber for Ben White; 57' Noni Madueke for Max Dowman; 70' Eberechi Eze for Christos Tzolis; 86' Viktor Gyökeres for Kai Havertz
Cards: 9' Chris Richards (yellow, opp); 48' Ben White (yellow, own); 48' Darío Osorio (yellow, opp); 50' Riccardo Calafiori (yellow, own); 54' Max Dowman (yellow, own)
**Baseline XI change vs GW16 (4-2-3-1 → 4-3-3):** in — Max Dowman, Mikel Merino, Riccardo Calafiori, William Saliba; out — Bruno Guimarães, Ezri Konsa, Noni Madueke, Piero Hincapié.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 12 | H Manchester City | 34' | AGAINST | Erling Haaland | Joško Gvardiol | [no Understat] | — |
| 12 | H Manchester City | 40' | FOR | Kai Havertz | Mikel Merino | [no Understat] | — |
| 12 | H Manchester City | 48' | AGAINST | Enzo Fernández | Ayyoub Bouaddi | [no Understat] | — |
| 12 | H Manchester City | 83' | FOR | Jurriën Timber | — | [no Understat] | — |
| 13 | A Brentford | 29' | FOR | Eberechi Eze | — | [no Understat] | — |
| 13 | A Brentford | 88' | AGAINST | Dango Ouattara | Fabio Carvalho | [no Understat] | — |
| 14 | A Tottenham Hotspur | 37' | AGAINST | Mohammed Kudus | Andy Robertson | [no Understat] | — |
| 14 | A Tottenham Hotspur | 74' | FOR | Gabriel Magalhães | Declan Rice | [no Understat] | — |
| 15 | H Bournemouth | 9' | FOR | Kai Havertz | — | penalty | — |
| 15 | H Bournemouth | 32' | AGAINST | James Hill | Justin Kluivert | [no Understat] | — |
| 15 | H Bournemouth | 52' | FOR | Martin Ødegaard | — | penalty | — |
| 15 | H Bournemouth | 56' | FOR | Bruno Guimarães | — | [no Understat] | — |
| 15 | H Bournemouth | 75' | FOR | Martin Ødegaard | Christos Tzolis | [no Understat] | — |
| 16 | H Manchester United | 7' | FOR | Christos Tzolis | Gabriel Magalhães | [no Understat] | — |
| 16 | H Manchester United | 32' | FOR | Piero Hincapié | Ben White | [no Understat] | — |
| 16 | H Manchester United | 45' | AGAINST | Bruno Fernandes | — | penalty | — |
| 16 | H Manchester United | 49' | FOR | Kai Havertz | Ben White | [no Understat] | — |
| 16 | H Manchester United | 52' | AGAINST | Bruno Fernandes | Marcus Rashford | [no Understat] | — |
| 17 | A Crystal Palace | 71' | FOR | Kai Havertz | Martin Ødegaard | [no Understat] | — |
| 17 | A Crystal Palace | 80' | AGAINST | Axel Disasi | Daichi Kamada | [no Understat] | — |
Scored 29: [no Understat] 14, open play 10, penalty 3, [unmatched] 2 · Conceded 15: [no Understat] 9, open play 3, set piece 1, corner 1, penalty 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW15 FOR v Bournemouth 9' Kai Havertz [pen]: — no commentary line — · before: 7' Attempt missed. James Hill (Bournemouth) header from very close range is too high. Assisted  ‹ 7' Penalty Arsenal. Christos Tzolis draws a foul in the penalty area. ‹ 7' Penalty conceded by Tyler Adams (Bournemouth) after a foul in the penalty area.
- GW15 AG v Bournemouth 32' James Hill (assist Justin Kluivert): — no commentary line — · before: 31' Foul by Christos Tzolis (Arsenal). ‹ 31' Justin Kluivert (Bournemouth) wins a free kick in the attacking half. ‹ 29' Foul by Riccardo Calafiori (Arsenal).
- GW15 FOR v Bournemouth 52' Martin Ødegaard [pen]: — no commentary line — · before: 49' Penalty conceded by Tyler Adams (Bournemouth) after a foul in the penalty area. ‹ 49' Penalty Arsenal. Riccardo Calafiori draws a foul in the penalty area. ‹ 49' VAR Decision: Penalty Arsenal.
- GW15 FOR v Bournemouth 56' Bruno Guimarães: — no commentary line — · before: 54' Corner, Bournemouth. Conceded by Ben White. ‹ 52' Goal! Arsenal 2, Bournemouth 1. Martin Ødegaard (Arsenal) converts the penalty with a left  ‹ 49' Penalty conceded by Tyler Adams (Bournemouth) after a foul in the penalty area.
- GW15 FOR v Bournemouth 75' Martin Ødegaard (assist Christos Tzolis): — no commentary line — · before: 74' Attempt missed. Ryan Christie (Bournemouth) right footed shot from outside the box is high  ‹ 73' Corner, Bournemouth. Conceded by Max Dowman. ‹ 72' Substitution, Arsenal. Max Dowman replaces Noni Madueke.
- GW16 FOR v Manchester United 7' Christos Tzolis (assist Gabriel Magalhães): — no commentary line — · before: 6' Foul by Bruno Fernandes (Manchester United). ‹ 6' Ezri Konsa (Arsenal) wins a free kick on the right wing. ‹  First Half begins.
- GW16 FOR v Manchester United 32' Piero Hincapié (assist Ben White): — no commentary line — · before: 30' Attempt saved. Ezri Konsa (Arsenal) header from the left side of the box is saved in the to ‹ 29' Attempt blocked. Noni Madueke (Arsenal) left footed shot from the right side of the box is  ‹ 29' Attempt saved. Piero Hincapié (Arsenal) right footed shot from the centre of the box is sav
- GW16 AG v Manchester United 45+4' Bruno Fernandes [pen]: — no commentary line — · before: 45+2' Penalty conceded by Gabriel Magalhães (Arsenal) after a foul in the penalty area. ‹ 45+2' Penalty Manchester United. Harry Maguire draws a foul in the penalty area. ‹ 45+2' Gabriel Magalhães (Arsenal) is shown the yellow card for a bad foul.
- GW16 FOR v Manchester United 49' Kai Havertz (assist Ben White): — no commentary line — · before: 46' Foul by Ben White (Arsenal). ‹ 46' Bruno Fernandes (Manchester United) wins a free kick in the defensive half. ‹ 46' Ben White (Arsenal) wins a free kick in the defensive half.
- GW16 AG v Manchester United 52' Bruno Fernandes (assist Marcus Rashford): — no commentary line — · before: 49' Goal! Arsenal 3, Manchester United 1. Kai Havertz (Arsenal) left footed shot from very clos ‹ 46' Foul by Ben White (Arsenal). ‹ 46' Bruno Fernandes (Manchester United) wins a free kick in the defensive half.
- GW17 FOR v Crystal Palace 71' Kai Havertz (assist Martin Ødegaard): — no commentary line — · before: 70' Substitution, Arsenal. Eberechi Eze replaces Christos Tzolis. ‹ 68' Foul by Yéremy Pino (Crystal Palace). ‹ 68' Mikel Merino (Arsenal) wins a free kick in the attacking half.
- GW17 AG v Crystal Palace 80' Axel Disasi (assist Daichi Kamada): — no commentary line — · before: 79' Darío Osorio (Crystal Palace) wins a free kick in the attacking half. ‹ 79' Foul by Eberechi Eze (Arsenal). ‹ 74' Foul by Axel Disasi (Crystal Palace).

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW12 H v Manchester City 34' Erling Haaland: no structured culprit — reports only
- GW12 H v Manchester City 48' Enzo Fernández: no structured culprit — reports only
  · GW12 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Noni Madueke [CONFIRMED — SofaScore error flag]
  · GW12 other flags: Martin Ødegaard lastManTackle 1; Gabriel Magalhães errorLeadToAShot 1; Jurriën Timber errorLeadToAShot 1
- GW13 A v Brentford 88' Dango Ouattara: no structured culprit — reports only
  · GW13 other flags: Gabriel Magalhães clearanceOffLine 1
- GW14 A v Tottenham Hotspur 37' Mohammed Kudus: no structured culprit — reports only
- GW15 H v Bournemouth 32' James Hill: no structured culprit — reports only
  · GW15 other flags: Bruno Guimarães errorLeadToAShot 1
- GW16 H v Manchester United 45' Bruno Fernandes [pen]: Gabriel Magalhães conceded the penalty [CONFIRMED — SofaScore]
- GW16 H v Manchester United 52' Bruno Fernandes: no structured culprit — reports only
  · GW16 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Ezri Konsa [CONFIRMED — SofaScore error flag]
- GW17 A v Crystal Palace 80' Axel Disasi: no structured culprit — reports only
  · GW17 other flags: Ben White errorLeadToAShot 1; William Saliba lastManTackle 1

### xG by situation (E5, Understat, 8 matches: GW1, 2, 3, 4, 5, 6, 7, 8)
| Situation | Shots for | xG for | Goals for | Shots against | xG against | Goals against |
|---|---|---|---|---|---|---|
| open play | 79 | 10.70 | 11 | 63 | 5.55 | 3 |
| corner | 20 | 2.19 | 1 | 13 | 1.57 | 1 |
| set piece | 5 | 1.26 | 0 | 6 | 0.19 | 1 |
| direct FK | 2 | 0.13 | 0 | 3 | 0.18 | 0 |
| penalty | 1 | 0.76 | 1 | 1 | 0.76 | 0 |
Totals per match: xG 1.88 (npxG 1.79) for, xGA 1.03 (np 0.94) against · dead-ball share of xG 29% for, 33% against · penalties won 1, conceded 1 (E9; includes missed).

**Corner shot zones (E6, Understat; lane from the attacking team's view, side of delivery not published):** for — 20 shots, xG 2.19, 1 goals, headed 11: 6-yard box, central 8 shots, xG 1.40, 1 goals; penalty area, central 6 shots, xG 0.65, 0 goals; outside box, left 2 shots, xG 0.05, 0 goals · against — 13 shots conceded, xG 1.57, 1 goals, headed 3: 6-yard box, central 3 shots, xG 1.09, 1 goals; penalty area, central 4 shots, xG 0.33, 0 goals; penalty area, right 1 shots, xG 0.07, 0 goals. Delivery type (in/out-swinging) and first-contact winner are video items — see the narrative Set pieces block.

**Set-piece defending (F10, 8 league matches):** corners faced 31 · corner shots conceded 13 (headed 3), xG 1.57, goals 1 · xG per corner faced 0.051 (rank 11 of 20, 1 = weakest) · weak zone: six-yard box (1.09 xG, 69% of theirs v 65% league) · signal: **neutral** [DERIVED] · scheme: not recorded  (claude/set-piece-takers.md)

**Corners (E10 data layer):** observed takers GW1–17 [CONFIRMED — LiveScore Block L, 76 corners; side L/R as LiveScore records it; foot from SofaScore]: Declan Rice 34 (34L/0R, 6 short, right foot); Bukayo Saka 19 (0L/19R, 4 short, left foot); Martin Oedegaard 15 (0L/15R, 2 short, left foot); Noni Madueke 7 (0L/7R, 2 short, left foot). First contact on corners that ended in a shot (Understat) — for: Gabriel 4 (3 headed), Riccardo Calafiori 3 (2 headed), Ezri Konsa Ngoyo 3 (2 headed) — 1 goal, Kai Havertz 2 (2 headed), Christos Tzolis 2 · against (who beat them): Murillo 2 (1 headed), Nordi Mukiele 2, Chema Andres 1 (1 headed) — 1 goal, Pascal Struijk 1 (1 headed), Reece James 1. Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 44.0 (rank 3 of 20, 1 = highest line) · block length 21.2 (rank 10, 1 = most compact) · width 63.4. Per match: GW12 H v Manchester City 4-2-3-1: back line 42, front 62, length 20, width 64 (56% poss); GW13 A v Brentford 4-2-3-1: back line 43, front 66, length 23, width 63 (50% poss); GW14 A v Tottenham Hotspur 4-2-3-1: back line 45, front 64, length 19, width 62 (60% poss); GW15 H v Bournemouth 4-2-3-1: back line 46, front 69, length 23, width 64 (54% poss); GW16 H v Manchester United 4-2-3-1: back line 40, front 61, length 21, width 64 (49% poss); GW17 A v Crystal Palace 4-3-3: back line 45, front 69, length 23, width 64 (66% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 2 league match(es) v LB-coded sides — xG 1.51/match and 3.0 pts/match v 1.78 and 2.1 against the rest → **struggles — chance creation drops** (threshold: xG v LB at least 90% of the rest). GW4 A v Sunderland 2–0, xG 1.88, box shots 8, poss 57%; GW7 A v Nottingham Forest 1–0, xG 1.14, box shots 7, poss 74%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Saka 5, Rice 5, White 1** · FPL editorial order: Rice #1, Saka #2, Ødegaard #3
- Direct free-kick shooters: **Eze 1, Odegaard 1** · FPL order: Rice #1, Saka #2, Eze #3
- Penalties taken: **Saka 1** · FPL order: Saka #1, Gyökeres #2, Ødegaard #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Rice 2, Odegaard 1**
- Corner targets (headed shots from corners): **Gabriel 3, Calafiori 2, Havertz 2, Ngoyo 2** · corner shots 20
- **DISAGREEMENT:** observed corner taker Bukayo Saka (5) v FPL #1 Rice — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Martin Ødegaard 18 (1.16/90, percentile 99, 1391 min); Mikel Merino 4 (0.77/90, percentile 96, 466 min); Bruno Guimarães 7 (0.73/90, percentile 95, 864 min); Myles Lewis-Skelly 3 (0.53/90, percentile 91, 505 min); Viktor Gyökeres 2 (0.53/90, percentile 91, 340 min); Bukayo Saka 3 (0.45/90, percentile 89, 598 min); Jurriën Timber 3 (0.39/90, percentile 86, 684 min) · club total 48 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 374 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 9.72, field tilt 68.9, possession 64.7%, box entries 21, direct speed 1.71, SCA 40; GW2: PPDA 12.67, field tilt 64.4, possession 61.1%, box entries 13, direct speed 2.2, SCA 13; GW3: PPDA 9.5, field tilt 59.8, possession 54.6%, box entries 21, direct speed 3.05, SCA 32; GW4: PPDA 7.5, field tilt 54.6, possession 56.9%, box entries 15, direct speed 2.08, SCA 20; GW5: PPDA 12.57, field tilt 54.9, possession 60%, box entries 13, direct speed 1.82, SCA 21; GW6: PPDA 9.81, field tilt 70.8, possession 58.2%, box entries 20, direct speed 2.78, SCA 26; GW7: PPDA 7.12, field tilt 76.3, possession 73.3%, box entries 12, direct speed 1.77, SCA 18; GW8: PPDA 8.24, field tilt 65.1, possession 58.4%, box entries 21, direct speed 2.43, SCA 40; GW9: PPDA 11.5, field tilt 38.9, possession 43.6%, box entries 12, direct speed 3.01, SCA 19; GW10: PPDA 13.18, field tilt 76.2, possession 66.8%, box entries 30, direct speed 2.58, SCA 42; GW11: PPDA 9.57, field tilt 66.8, possession 65.8%, box entries 9, direct speed 2.3, SCA 25; GW12: PPDA 8.22, field tilt 54.3, possession 56%, box entries 18, direct speed 1.94, SCA 26; GW13: PPDA 10.79, field tilt 61.1, possession 49.2%, box entries 19, direct speed 2.41, SCA 33; GW14: PPDA 6.56, field tilt 60.3, possession 60.4%, box entries 17, direct speed 1.48, SCA 20; GW15: PPDA 10.39, field tilt 58, possession 54.1%, box entries 25, direct speed 1.92, SCA 26; GW16: PPDA 13.89, field tilt 45.2, possession 48.5%, box entries 12, direct speed 1.71, SCA 19; GW17: PPDA 8.96, field tilt 72.8, possession 66.2%, box entries 13, direct speed 1.85, SCA 18

**Zone 14 (C13, SofaScore heat-map points, 17 league matches):** for 29.5/match (rank 9 of 20) · conceded 26.9/match (rank 14 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 12.1/match · allowed 4.2/match · PPDA 9.7. Per match for/allowed: GW3 17/5; GW4 5/5; GW5 10/6; GW6 11/1; GW7 10/6; GW8 18/4 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: David Raya (16, 3/3)
- DEF: Gabriel Magalhães (16, 3/3), Ben White (11, 3/3), Riccardo Calafiori (11, 2/3), Ezri Konsa (9, 1/3)
- MID: Martin Ødegaard (16, 3/3), Declan Rice (14, 3/3), Noni Madueke (13, 2/3), Christos Tzolis (12, 3/3), Bruno Guimarães (12, 2/3)
- FWD: Kai Havertz (14, 3/3)
- Contested slots: none · Excluded (FPL flag): none
- Absent last match (E12, SofaScore list): Lewis-Skelly (Back Injury; doubtful)
- Substitutions this season (C3): GW15 82' Kai Havertz→Viktor Gyökeres GAME-STATE; GW15 72' Noni Madueke→Max Dowman GAME-STATE; GW15 71' Riccardo Calafiori→Piero Hincapié GAME-STATE; GW16 83' Martin Ødegaard→Mikel Merino TACTICAL; GW16 83' Bruno Guimarães→Martín Zubimendi TACTICAL; GW16 75' Noni Madueke→Eberechi Eze TACTICAL; GW16 75' Ben White→Jurriën Timber TACTICAL; GW17 86' Kai Havertz→Viktor Gyökeres LATE; GW17 70' Christos Tzolis→Eberechi Eze TACTICAL; GW17 57' Max Dowman→Noni Madueke CARD-RISK; GW17 56' Riccardo Calafiori→Piero Hincapié CARD-RISK; GW17 56' Ben White→Jurriën Timber CARD-RISK

### First-choice players and absences (F14) — generated 2026-12-29 07:35 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | David Raya | start weight 16 | OK | a 100% | — | — |
| CB | Gabriel Magalhães | start weight 16 | OK | a | William Saliba | — |
| CB | Ezri Konsa | start weight 9 | OK | a 100% | William Saliba | — |
| xGI #1 | Martin Ødegaard | xGI 7.82 | OK | a | Noni Madueke | — |
| xGI #2 | Kai Havertz | xGI 6.32 | OK | a 100% | Noni Madueke | — |
| Penalties #1 (FPL) | Saka | FPL order | **OUT** | i 0% — Thigh injury - Expected back 2 Jan | Gyökeres | opposing defenders' negative set-piece pairing removed; own pairings built on him dropped |
| Direct FK #1 (FPL) | Rice | FPL order | OK | a 100% | Eze | — |
| Corners (observed) | Declan Rice | 34 corners taken | OK | a 100% | Bukayo Saka | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 H Coventry City: Ezri Konsa (did not start) · GW2 A Aston Villa: Ezri Konsa (did not start) · GW3 H Chelsea: all started · GW4 A Sunderland: all started · GW5 A Brighton & Hove Albion: all started · GW6 H Leeds United: all started · GW7 A Nottingham Forest: all started · GW8 H Everton: Kai Havertz (did not start) · GW9 A Liverpool FC: all started · GW10 H Hull City: all started · GW11 A Newcastle United: all started · GW12 H Manchester City: all started · GW13 A Brentford: Ezri Konsa (did not start), Kai Havertz (did not start) · GW14 A Tottenham Hotspur: all started · GW15 H Bournemouth: Ezri Konsa (did not start) · GW16 H Manchester United: all started · GW17 A Crystal Palace: Ezri Konsa (did not start)

### Next fixtures (all competitions)
- Wed 30 Dec 19:30 UTC · Premier League R18 · A v Fulham
- Sat 02 Jan 15:00 UTC · Premier League R19 · H v Ipswich Town
- Tue 05 Jan 19:30 UTC · Premier League R20 · H v Brentford
- Fri 08 Jan 19:45 UTC · FA Cup R3 · A v Bradford City
- Sat 16 Jan 15:00 UTC · Premier League R21 · A v Hull City
- Wed 20 Jan 20:00 UTC · UEFA Champions League R7 · A v Real Betis

### FPL availability flags (players with league minutes this season)
Saka — Thigh injury - Expected back 2 Jan (0%)
<!-- AUTO:END -->
### Match-log facts (FX-09, one line per league match)
- GW1 H Coventry City 3–0 · xG 1.88–0.20 · poss 64% · 4-2-3-1 · scorers: Kai Havertz 15', Bukayo Saka 23', Martin Ødegaard 49'
- GW2 A Aston Villa 1–0 · xG 1.04–0.33 · poss 61% · 4-2-3-1 · scorers: Bukayo Saka 59'
- GW3 H Chelsea 2–1 · xG 2.11–0.35 · poss 55% · 4-2-3-1 · scorers: Kai Havertz 25', Martin Ødegaard 50'
- GW4 A Sunderland 2–0 · xG 1.88–1.80 · poss 57% · 4-2-3-1 · scorers: Bruno Guimarães 58', Bukayo Saka 90'
- GW5 A Brighton & Hove Albion 0–3 · xG 1.63–1.31 · poss 60% · 4-2-3-1 · scorers: none
- GW6 H Leeds United 2–1 · xG 2.33–0.62 · poss 58% · 4-2-3-1 · scorers: Riccardo Calafiori 62', Bruno Guimarães 70'
- GW7 A Nottingham Forest 1–0 · xG 1.14–0.90 · poss 74% · 4-2-3-1 · scorers: Noni Madueke 80'
- GW8 H Everton 2–0 · xG 1.96–0.63 · poss 58% · 4-2-3-1 · scorers: Ezri Konsa 7', Gabriel Magalhães 68'
- GW9 A Liverpool FC 1–0 · xG 0.98–1.05 · poss 44% · 4-2-3-1 · scorers: Kai Havertz 16'
- GW10 H Hull City 1–0 · xG 1.26–0.36 · poss 67% · 4-2-3-1 · scorers: Martin Ødegaard 72'
- GW11 A Newcastle United 2–2 · xG 1.49–1.71 · poss 66% · 4-2-3-1 · scorers: Eberechi Eze 33', Noni Madueke 78'
- GW12 H Manchester City 2–2 · xG 1.95–1.04 · poss 56% · 4-2-3-1 · scorers: Kai Havertz 40', Jurriën Timber 83'
- GW13 A Brentford 1–1 · xG 2.90–1.41 · poss 50% · 4-2-3-1 · scorers: Eberechi Eze 29'
- GW14 A Tottenham Hotspur 1–1 · xG 0.92–1.51 · poss 60% · 4-2-3-1 · scorers: Gabriel Magalhães 74'
- GW15 H Bournemouth 4–1 · xG 3.71–1.72 · poss 54% · 4-2-3-1 · scorers: Kai Havertz 9', Martin Ødegaard 52', Bruno Guimarães 56', Martin Ødegaard 75'
- GW16 H Manchester United 3–2 · xG 1.19–2.84 · poss 49% · 4-2-3-1 · scorers: Christos Tzolis 7', Piero Hincapié 32', Kai Havertz 49'
- GW17 A Crystal Palace 1–1 · xG 1.33–0.55 · poss 66% · 4-3-3 · scorers: Kai Havertz 71'
### Corner takers observed (LiveScore Block L)
- Declan Rice: 34 corners (34 left, 0 right, 6 short)
- Bukayo Saka: 19 corners (0 left, 19 right, 4 short)
- Martin Oedegaard: 15 corners (0 left, 15 right, 2 short)
- Noni Madueke: 7 corners (0 left, 7 right, 2 short)
- Max Dowman: 1 corners (0 left, 1 right)
