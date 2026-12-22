# Arsenal — data doc
*Feeder-written (2026-12-22 07:41 UTC); do not edit. Narrative: `profiles/teams/arsenal.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-22 07:41 UTC)
**Manager:** Mikel Arteta · **Venue:** Emirates Stadium · **SofaScore:** https://www.sofascore.com/football/team/arsenal/42 · **FPL code:** ARS
**Table:** 1st, 37 pts (11W 4D 1L, GF 28 GA 14) · Home 1st (7-1-0, 19:7) · Away 3rd (4-3-1, 9:7)
**Standing context (F15):** 22 league games left · points v 4th +8, v 5th +10, v 17th (last safe) +24, v 18th +25 · goal difference +14
**Suspension watch (D7, all players of the club):** Gabriel — 🟨 2 from a ban (3/5); Madueke — 🟨 2 from a ban (3/5); Tzolis — 🟨 2 from a ban (3/5) [FPL]
**Goal timing & game state (F17, 16 league matches):** goals after 75′ — for 4/28 (14%), against 1/14 (7%) · scored first 11, conceded first 5 (31% of matches), goalless 0 · points from losing positions 9 of 18 (6 matches behind at some point) · points from winning positions 35 of 39 (13 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Gabriel (DEF) 8.4/90, hit 5/16; Konsa (DEF) 7.7/90, hit 5/13; Rice (MID) 9.4/90, hit 3/15; Bruno G. (MID) 9.6/90, hit 1/14; Saliba (DEF) 9.0/90, hit 1/2
**Manager tenure (F13, SofaScore):** Mikel Arteta since 22 Dec 2019 · 377 matches in charge, all competitions (233W 66D 78L) · 16 league matches this season · contract to 30 Jun 2030 · previous club — · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Tottenham Hotspur — last 4: Dec 2026 Premier League Tottenham Hotspur 1–1 Arsenal (yellows 2–1, xG 1.51–0.92); Feb 2026 Premier League Tottenham Hotspur 1–4 Arsenal (yellows 2–1, xG 0.70–2.07); Nov 2025 Premier League Arsenal 4–1 Tottenham Hotspur (yellows 1–3, xG 1.93–0.07); Jan 2025 Premier League Arsenal 2–1 Tottenham Hotspur (yellows 3–1, xG 1.45–0.78) · 14 yellows in 4 | v Chelsea — last 4: Sep 2026 Premier League Arsenal 2–1 Chelsea (yellows 2–4, xG 2.05–0.39); Mar 2026 Premier League Arsenal 2–1 Chelsea (yellows 1–5, reds 0–1, xG 1.09–1.07); Feb 2026 EFL Cup Arsenal 1–0 Chelsea (yellows 0–3, xG 1.14–1.02); Jan 2026 EFL Cup Chelsea 2–3 Arsenal (yellows 4–4, xG 0.85–2.58) · 23 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 55.8%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 1.5/match (line height), fast breaks 1.0/match (season), both sides' xG 3.73/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 11 (permanent 6, loan 0, free 0, loan returns 5) · out 12 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 16 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 28.33 | 6 | Big chances against | 27 | 1 |
| xGOT | 28.63 | 4 | Box shots against | 127 | 5 |
| xA | 21.75 | 2 | Corners against | 69 | 5 |
| Shots | 215 | 11 | Crosses faced | 257 | 8 |
| SoT | 81 | 7 | Dribbled past | 86 | 1 |
| Big chances | 48 | 5 | Errors→shot | 17 | 16 |
| Shots in box | 155 | 8 | GK goals prevented | 0.80 | 8 |
| Corners | 80 | 10 | Clearances | 347 | 16 |
| Crosses | 250 | 17 | Tackles | 210 | 19 |
| Fast breaks | 16 | 13 | Interceptions | 117 | 18 |
| FK shots | 3 | 16 | Def. contributions | 731 | 19 |
| Possession % | 58.31 | 4 | Aerial % | 50.50 | 10 |
| Pass % | 85.74 | 3 | Duel % | 52.33 | 2 |
| Long balls | 422 | 19 | Fouls | 163 | 3 |
| Dribbles | 100 | 14 | Yellows | 26 | 3 |
| Shots against | 197 | 8 | Km covered | 1925 | 1 |
| SoT against | 51 | 1 | Sprints | 1775 | 10 |
Per match: xG 1.77 · xGOT 1.79 · shots 13.4 · shots against 12.3 · big chances 3.0 for / 1.7 against · corners 5.0 / 4.3 · crosses 15.6 / 16.1 · possession 58.3%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11 | A | Newcastle United | 2–2 | 1.49/— | 1.71/— | 66 | 13/12 | 4/3 | 10/5 | 1/4 | 4/3 | 3/6 | 15/1 v 14/2 | 3/3 |
| 12 | H | Manchester City | 2–2 | 1.95/— | 1.04/— | 56 | 13/15 | 5/5 | 11/10 | 3/6 | 6/1 | 6/3 | 15/4 v 12/5 | 0/3 |
| 13 | A | Brentford | 1–1 | 2.90/— | 1.41/— | 50 | 17/13 | 6/4 | 13/10 | 6/2 | 4/2 | 3/3 | 8/3 v 21/3 | 2/1 |
| 14 | A | Tottenham Hotspur | 1–1 | 0.92/— | 1.51/— | 60 | 10/13 | 4/4 | 7/8 | 2/4 | 2/3 | 3/3 | 17/5 v 11/3 | 2/4 |
| 15 | H | Bournemouth | 4–1 | 3.71/— | 1.72/— | 54 | 13/18 | 8/3 | 11/13 | 3/3 | 5/2 | 5/6 | 14/3 v 18/8 | 0/2 |
| 16 | H | Manchester United | 3–2 | 1.19/— | 2.84/— | 49 | 11/16 | 6/6 | 10/14 | 3/6 | 3/4 | 4/6 | 11/5 v 14/4 | 2/1 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11 | A | Newcastle United | 2–2 | 4-2-3-1 | 7/20 | 3/3 | 0/0 | 529/262 | 61/31 | Dowman (ban (red)), Saka (Muscle Injury), Zubimendi (Hamstring Injury) | Jaouen (Hamstring Injury), Joelinton (Knock Injury) | Chris Kavanagh |
| 12 | H | Manchester City | 2–2 | 4-2-3-1 | 18/14 | 4/4 | 0/0 | 467/373 | 62/48 | Zubimendi (Hamstring Injury), Rice (Lack of Fitness; doubtful) | Semenyo (Leg Injury), Cherki (Lack of Fitness; doubtful) | John Brooks |
| 13 | A | Brentford | 1–1 | 4-2-3-1 | 11/8 | 2/1 | 0/0 | 442/439 | 51/63 | Zubimendi (Hamstring Injury) | Thiago (ban (red)), Hickey (Hamstring Injury), Wilson (Foot Injury), Furo (Knee Surgery), Collins (Knee Injury), Henry (Muscle Injury) | Samuel Barrott |
| 14 | A | Tottenham Hotspur | 1–1 | 4-2-3-1 | 12/16 | 1/2 | 0/0 | 535/348 | 49/54 | Zubimendi (Hamstring Injury) | Tel (Hamstring Injury), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury) | Michael Oliver |
| 15 | H | Bournemouth | 4–1 | 4-2-3-1 | 6/12 | 0/1 | 0/0 | 497/422 | 55/59 | Saka (Muscle Injury) | Tóth (Hamstring Injury), Sánchez (Ankle Injury), Araujo (Thigh Injury) | Andy Madley |
| 16 | H | Manchester United | 3–2 | 4-2-3-1 | 11/12 | 2/4 | 0/0 | 484/516 | 49/63 | Saka (Muscle Injury) | Šeško (Leg Injury), Baleba (Hamstring Injury), Yoro (Hamstring Injury), Ugarte (Cruciate Ligament Injury), Martínez (Knock Injury; doubtful), Ligt (Knock Injury; doubtful) | Jarred Gillett |
Per match: fouls 10.2 / 14.9 · yellows 1.62 / 3.12 · reds 0 / 1 (season) · offsides forced 1.3, committed 3.1 · crosses attempted 15.6 / faced 16.1. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (8): xG 2.05 for / 0.97 against per match · Away (8): xG 1.50 / 1.25. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW16 H v Manchester United 3–2 (Sun 20 Dec 16:30 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| David Raya | G | 90 | 7.2 | 0.00 | 0.00 | 0 | 0 | 2 | 0 | 60 |
| Ben White | D | 75 | 8.2 | 0.00 | 0.55 | 2 | 0 | 4 | 0 | 62 |
| Ezri Konsa | D | 90 | 6.4 | 0.01 | 0.00 | 0 | 1 | 4 | 0 | 67 |
| Gabriel Magalhães | D | 90 | 6.5 | 0.00 | 0.01 | 1 | 0 | 9 | 0 | 71 |
| Piero Hincapié | D | 90 | 7.3 | 0.14 | 0.15 | 1 | 2 | 7 | 0 | 49 |
| Declan Rice | M | 90 | 7.1 | 0.00 | 0.03 | 0 | 0 | 7 | 1 | 78 |
| Bruno Guimarães | M | 83 | 7.5 | 0.10 | 0.20 | 2 | 2 | 3 | 1 | 53 |
| Noni Madueke | M | 75 | 6 | 0.36 | 0.05 | 1 | 3 | 1 | 1 | 32 |
| Martin Ødegaard | M | 83 | 6.8 | 0.00 | 0.10 | 2 | 0 | 1 | 5 | 46 |
| Christos Tzolis | M | 90 | 7.9 | 0.08 | 0.04 | 1 | 2 | 1 | 3 | 41 |
| Kai Havertz | F | 90 | 7.2 | 0.49 | 0.04 | 1 | 1 | 1 | 0 | 44 |
Subs used: Jurriën Timber (15'), Eberechi Eze (15'), Mikel Merino (12'), Martín Zubimendi (12')
Goals: 7' Christos Tzolis (assist Gabriel Magalhães) [own]; 32' Piero Hincapié (assist Ben White) [own]; 45' Bruno Fernandes [opp, penalty]; 49' Kai Havertz (assist Ben White) [own]; 52' Bruno Fernandes (assist Marcus Rashford) [opp]
Substitutions (own): 75' Eberechi Eze for Noni Madueke; 75' Jurriën Timber for Ben White; 83' Mikel Merino for Martin Ødegaard; 83' Martín Zubimendi for Bruno Guimarães
Cards: 35' Mason Mount (yellow, opp); 45' Gabriel Magalhães (yellow, own); 45' Christos Tzolis (yellow, own); 64' Andrey Santos (yellow, opp); 74' Marcus Rashford (yellow, opp); 83' Noussair Mazraoui (yellow, opp)
**Baseline XI change vs GW15 (4-2-3-1 → 4-2-3-1):** in — Ezri Konsa, Piero Hincapié; out — Riccardo Calafiori, William Saliba.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 11 | A Newcastle United | 33' | FOR | Eberechi Eze | Kai Havertz | [no Understat] | — |
| 11 | A Newcastle United | 49' | AGAINST | Harvey Barnes | William Osula | [no Understat] | — |
| 11 | A Newcastle United | 62' | AGAINST | Malick Thiaw | Joe Willock | [no Understat] | — |
| 11 | A Newcastle United | 78' | FOR | Noni Madueke | Martin Ødegaard | [no Understat] | — |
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
Scored 28: [no Understat] 13, open play 10, penalty 3, [unmatched] 2 · Conceded 14: [no Understat] 8, open play 3, set piece 1, corner 1, penalty 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW14 AG v Tottenham Hotspur 37' Mohammed Kudus (assist Andy Robertson): — no commentary line — · before: 36' Attempt saved. Sandro Tonali (Tottenham Hotspur) left footed shot from the centre of the bo ‹ 36' Corner, Tottenham Hotspur. Conceded by David Raya. ‹ 35' Luca Williams-Barnett (Tottenham Hotspur) wins a free kick in the defensive half.
- GW14 FOR v Tottenham Hotspur 74' Gabriel Magalhães (assist Declan Rice): — no commentary line — · before: 73' Attempt saved. Viktor Gyökeres (Arsenal) right footed shot from the right side of the six y ‹ 71' Substitution, Tottenham Hotspur. Lucas Bergvall replaces James Maddison. ‹ 70' Attempt blocked. Jurriën Timber (Arsenal) header from the right side of the six yard box is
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

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW11 A v Newcastle United 49' Harvey Barnes: no structured culprit — reports only
- GW11 A v Newcastle United 62' Malick Thiaw: no structured culprit — reports only
  · GW11 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Martin Ødegaard [CONFIRMED — SofaScore error flag]
  · GW11 other flags: Myles Lewis-Skelly errorLeadToAShot 1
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

**Corners (E10 data layer):** observed takers GW1–16 [CONFIRMED — LiveScore Block L, 76 corners; side L/R as LiveScore records it; foot from SofaScore]: Declan Rice 34 (34L/0R, 6 short, right foot); Bukayo Saka 19 (0L/19R, 4 short, left foot); Martin Oedegaard 15 (0L/15R, 2 short, left foot); Noni Madueke 7 (0L/7R, 2 short, left foot). First contact on corners that ended in a shot (Understat) — for: Gabriel 4 (3 headed), Riccardo Calafiori 3 (2 headed), Ezri Konsa Ngoyo 3 (2 headed) — 1 goal, Kai Havertz 2 (2 headed), Christos Tzolis 2 · against (who beat them): Murillo 2 (1 headed), Nordi Mukiele 2, Chema Andres 1 (1 headed) — 1 goal, Pascal Struijk 1 (1 headed), Reece James 1. Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 43.9 (rank 3 of 20, 1 = highest line) · block length 21.0 (rank 9, 1 = most compact) · width 63.3. Per match: GW11 A v Newcastle United 4-2-3-1: back line 44, front 63, length 20, width 63 (66% poss); GW12 H v Manchester City 4-2-3-1: back line 42, front 62, length 20, width 64 (56% poss); GW13 A v Brentford 4-2-3-1: back line 43, front 66, length 23, width 63 (50% poss); GW14 A v Tottenham Hotspur 4-2-3-1: back line 45, front 64, length 19, width 62 (60% poss); GW15 H v Bournemouth 4-2-3-1: back line 46, front 69, length 23, width 64 (54% poss); GW16 H v Manchester United 4-2-3-1: back line 40, front 61, length 21, width 64 (49% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 2 league match(es) v LB-coded sides — xG 1.51/match and 3.0 pts/match v 1.81 and 2.2 against the rest → **struggles — chance creation drops** (threshold: xG v LB at least 90% of the rest). GW4 A v Sunderland 2–0, xG 1.88, box shots 8, poss 57%; GW7 A v Nottingham Forest 1–0, xG 1.14, box shots 7, poss 74%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Saka 5, Rice 5, White 1** · FPL editorial order: Rice #1, Saka #2, Ødegaard #3
- Direct free-kick shooters: **Eze 1, Odegaard 1** · FPL order: Rice #1, Saka #2, Eze #3
- Penalties taken: **Saka 1** · FPL order: Saka #1, Gyökeres #2, Ødegaard #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Rice 2, Odegaard 1**
- Corner targets (headed shots from corners): **Gabriel 3, Calafiori 2, Havertz 2, Ngoyo 2** · corner shots 20
- **DISAGREEMENT:** observed corner taker Bukayo Saka (5) v FPL #1 Rice — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Martin Ødegaard 16 (1.11/90, percentile 99, 1301 min); Bruno Guimarães 7 (0.73/90, percentile 96, 864 min); Viktor Gyökeres 2 (0.54/90, percentile 92, 336 min); Myles Lewis-Skelly 3 (0.53/90, percentile 91, 505 min); Mikel Merino 2 (0.48/90, percentile 89, 376 min); Bukayo Saka 3 (0.45/90, percentile 88, 598 min); Jurriën Timber 3 (0.42/90, percentile 86, 650 min) · club total 44 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 370 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 9.72, field tilt 68.9, possession 64.7%, box entries 21, direct speed 1.71, SCA 40; GW2: PPDA 12.67, field tilt 64.4, possession 61.1%, box entries 13, direct speed 2.2, SCA 13; GW3: PPDA 9.5, field tilt 59.8, possession 54.6%, box entries 21, direct speed 3.05, SCA 32; GW4: PPDA 7.5, field tilt 54.6, possession 56.9%, box entries 15, direct speed 2.08, SCA 20; GW5: PPDA 12.57, field tilt 54.9, possession 60%, box entries 13, direct speed 1.82, SCA 21; GW6: PPDA 9.81, field tilt 70.8, possession 58.2%, box entries 20, direct speed 2.78, SCA 26; GW7: PPDA 7.12, field tilt 76.3, possession 73.3%, box entries 12, direct speed 1.77, SCA 18; GW8: PPDA 8.24, field tilt 65.1, possession 58.4%, box entries 21, direct speed 2.43, SCA 40; GW9: PPDA 11.5, field tilt 38.9, possession 43.6%, box entries 12, direct speed 3.01, SCA 19; GW10: PPDA 13.18, field tilt 76.2, possession 66.8%, box entries 30, direct speed 2.58, SCA 42; GW11: PPDA 9.57, field tilt 66.8, possession 65.8%, box entries 9, direct speed 2.3, SCA 25; GW12: PPDA 8.22, field tilt 54.3, possession 56%, box entries 18, direct speed 1.94, SCA 26; GW13: PPDA 10.79, field tilt 61.1, possession 49.2%, box entries 19, direct speed 2.41, SCA 33; GW14: PPDA 6.56, field tilt 60.3, possession 60.4%, box entries 17, direct speed 1.48, SCA 20; GW15: PPDA 10.39, field tilt 58, possession 54.1%, box entries 25, direct speed 1.92, SCA 26

**Zone 14 (C13, SofaScore heat-map points, 16 league matches):** for 29.1/match (rank 8 of 20) · conceded 27.5/match (rank 14 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 12.1/match · allowed 4.2/match · PPDA 9.7. Per match for/allowed: GW3 17/5; GW4 5/5; GW5 10/6; GW6 11/1; GW7 10/6; GW8 18/4 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: David Raya (16, 3/3)
- DEF: Gabriel Magalhães (16, 3/3), Ezri Konsa (12, 2/3), Riccardo Calafiori (11, 2/3), Ben White (9, 2/3)
- MID: Martin Ødegaard (16, 3/3), Bruno Guimarães (15, 3/3), Declan Rice (14, 3/3), Christos Tzolis (9, 2/3), Eberechi Eze (7, 1/3)
- FWD: Noni Madueke (15, 3/3)
- Contested slots: F Noni Madueke 15 v Kai Havertz 14 · Excluded (FPL flag): none
- Absent last match (E12, SofaScore list): Saka (Muscle Injury)
- Substitutions this season (C3): GW14 62' Martin Ødegaard→Mikel Merino CHASING; GW14 61' Riccardo Calafiori→Piero Hincapié CHASING; GW14 61' Kai Havertz→Viktor Gyökeres CHASING; GW15 90' Bruno Guimarães→Myles Lewis-Skelly LATE; GW15 82' Christos Tzolis→Eberechi Eze GAME-STATE; GW15 82' Kai Havertz→Viktor Gyökeres GAME-STATE; GW15 72' Noni Madueke→Max Dowman GAME-STATE; GW15 71' Riccardo Calafiori→Piero Hincapié GAME-STATE; GW16 83' Martin Ødegaard→Mikel Merino TACTICAL; GW16 83' Bruno Guimarães→Martín Zubimendi TACTICAL; GW16 75' Noni Madueke→Eberechi Eze TACTICAL; GW16 75' Ben White→Jurriën Timber TACTICAL

### First-choice players and absences (F14) — generated 2026-12-22 07:41 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | David Raya | start weight 16 | OK | a 100% | — | — |
| CB | Gabriel Magalhães | start weight 16 | OK | a | William Saliba | — |
| CB | Ezri Konsa | start weight 12 | OK | a 100% | William Saliba | — |
| xGI #1 | Martin Ødegaard | xGI 7.42 | OK | a | Noni Madueke | — |
| xGI #2 | Kai Havertz | xGI 5.75 | OK | a 100% | Noni Madueke | — |
| Penalties #1 (FPL) | Saka | FPL order | **OUT** | i 0% — Thigh injury - Expected back 27 Dec | Gyökeres | opposing defenders' negative set-piece pairing removed; own pairings built on him dropped |
| Direct FK #1 (FPL) | Rice | FPL order | OK | a 100% | Eze | — |
| Corners (observed) | Declan Rice | 34 corners taken | OK | a 100% | Bukayo Saka | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 H Coventry City: Ezri Konsa (did not start) · GW2 A Aston Villa: Ezri Konsa (did not start) · GW3 H Chelsea: all started · GW4 A Sunderland: all started · GW5 A Brighton & Hove Albion: all started · GW6 H Leeds United: all started · GW7 A Nottingham Forest: all started · GW8 H Everton: Kai Havertz (did not start) · GW9 A Liverpool FC: all started · GW10 H Hull City: all started · GW11 A Newcastle United: all started · GW12 H Manchester City: all started · GW13 A Brentford: Ezri Konsa (did not start), Kai Havertz (did not start) · GW14 A Tottenham Hotspur: all started · GW15 H Bournemouth: Ezri Konsa (did not start) · GW16 H Manchester United: all started

### Next fixtures (all competitions)
- Sun 27 Dec 19:00 UTC · Premier League R17 · A v Crystal Palace
- Wed 30 Dec 19:30 UTC · Premier League R18 · A v Fulham
- Sat 02 Jan 15:00 UTC · Premier League R19 · H v Ipswich Town
- Tue 05 Jan 19:30 UTC · Premier League R20 · H v Brentford
- Fri 08 Jan 19:45 UTC · FA Cup R3 · A v Bradford City
- Sat 16 Jan 15:00 UTC · Premier League R21 · A v Hull City

### FPL availability flags (players with league minutes this season)
Saka — Thigh injury - Expected back 27 Dec (0%)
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
### Corner takers observed (LiveScore Block L)
- Declan Rice: 34 corners (34 left, 0 right, 6 short)
- Bukayo Saka: 19 corners (0 left, 19 right, 4 short)
- Martin Oedegaard: 15 corners (0 left, 15 right, 2 short)
- Noni Madueke: 7 corners (0 left, 7 right, 2 short)
- Max Dowman: 1 corners (0 left, 1 right)
