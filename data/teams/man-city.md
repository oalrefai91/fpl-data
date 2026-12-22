# Manchester City — data doc
*Feeder-written (2026-12-22 07:41 UTC); do not edit. Narrative: `profiles/teams/man-city.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-22 07:41 UTC)
**Manager:** Enzo Maresca · **Venue:** Etihad Stadium · **SofaScore:** https://www.sofascore.com/football/team/manchester-city/17 · **FPL code:** MCI
**Table:** 2nd, 31 pts (9W 4D 3L, GF 32 GA 21) · Home 2nd (6-2-1, 19:12) · Away 5th (3-2-2, 13:9)
**Standing context (F15):** 22 league games left · points v 4th +2, v 5th +4, v 17th (last safe) +18, v 18th +19 · goal difference +11
**Suspension watch (D7, all players of the club):** Gvardiol — 🟨 2 from a ban (3/5); Anderson — 🟨 2 from a ban (3/5) [FPL]
**Goal timing & game state (F17, 16 league matches):** goals after 75′ — for 7/32 (22%), against 5/21 (24%) · scored first 10, conceded first 6 (38% of matches), goalless 0 · points from losing positions 5 of 18 (6 matches behind at some point) · points from winning positions 30 of 36 (12 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Anderson (MID) 11.0/90, hit 4/16; Khusanov (DEF) 8.4/90, hit 4/12; Ndiaye (MID) 7.0/90, hit 2/16; Matheus N. (DEF) 6.8/90, hit 2/11; Guéhi (DEF) 6.3/90, hit 2/15; Enzo (MID) 6.8/90, hit 1/15
**Manager tenure (F13, SofaScore):** Enzo Maresca since 01 Jul 2026 · 26 matches in charge, all competitions (15W 5D 6L) · 16 league matches this season · contract to 30 Jun 2029 · previous club Chelsea · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Manchester United — last 4: Sep 2026 Premier League Manchester United 0–1 Manchester City (yellows 1–2, reds 0–1, xG 1.00–1.10); Jan 2026 Premier League Manchester United 2–0 Manchester City (yellows 2–3, xG 2.24–0.46); Sep 2025 Premier League Manchester City 3–0 Manchester United (yellows 0–0, xG 2.63–1.52); Apr 2025 Premier League Manchester United 0–0 Manchester City (yellows 3–2, xG 0.91–0.49) · 13 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 57.5%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 1.7/match (line height), fast breaks 1.9/match (season), both sides' xG 3.16/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 17 (permanent 10, loan 0, free 0, loan returns 7) · out 19 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 16 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 31.70 | 1 | Big chances against | 38 | 10 |
| xGOT | 28.86 | 3 | Box shots against | 110 | 2 |
| xA | 22.47 | 1 | Corners against | 71 | 8 |
| Shots | 248 | 5 | Crosses faced | 232 | 2 |
| SoT | 83 | 6 | Dribbled past | 108 | 5 |
| Big chances | 53 | 2 | Errors→shot | 9 | 6 |
| Shots in box | 192 | 1 | GK goals prevented | 0.24 | 10 |
| Corners | 99 | 3 | Clearances | 319 | 18 |
| Crosses | 274 | 11 | Tackles | 218 | 18 |
| Fast breaks | 30 | 2 | Interceptions | 118 | 17 |
| FK shots | 3 | 16 | Def. contributions | 688 | 20 |
| Possession % | 62.50 | 1 | Aerial % | 54.37 | 3 |
| Pass % | 88.23 | 2 | Duel % | 51.33 | 6 |
| Long balls | 485 | 13 | Fouls | 179 | 8 |
| Dribbles | 187 | 1 | Yellows | 22 | 2 |
| Shots against | 160 | 1 | Km covered | 1818 | 15 |
| SoT against | 60 | 6 | Sprints | 1688 | 16 |
Per match: xG 1.98 · xGOT 1.80 · shots 15.5 · shots against 10.0 · big chances 3.3 for / 2.4 against · corners 6.2 / 4.4 · crosses 17.1 / 14.5 · possession 62.5%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11 | H | Fulham | 1–1 | 1.87/— | 0.74/— | 58 | 15/5 | 3/4 | 12/4 | 8/1 | 2/1 | 8/6 | 17/5 v 13/3 | 2/2 |
| 12 | A | Arsenal | 2–2 | 1.04/— | 1.95/— | 44 | 15/13 | 5/5 | 10/11 | 6/3 | 1/6 | 3/6 | 12/5 v 15/4 | 3/0 |
| 13 | H | Leeds United | 2–0 | 1.03/— | 0.49/— | 51 | 11/9 | 3/1 | 9/5 | 4/3 | 2/1 | 5/5 | 7/1 v 23/2 | 1/0 |
| 14 | A | Brentford | 1–1 | 2.37/— | 2.22/— | 46 | 17/14 | 7/4 | 13/13 | 8/2 | 2/1 | 4/7 | 15/1 v 25/4 | 3/1 |
| 15 | H | Chelsea | 3–3 | 3.12/— | 1.51/— | 68 | 15/7 | 6/3 | 13/4 | 7/2 | 5/2 | 13/5 | 20/3 v 7/1 | 0/2 |
| 16 | H | Hull City | 2–1 | 2.19/— | 0.42/— | 78 | 25/6 | 5/4 | 19/3 | 11/1 | 3/1 | 5/4 | 11/3 v 12/2 | 1/1 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11 | H | Fulham | 1–1 | 4-2-3-1 | 8/11 | 1/3 | 0/0 | 597/427 | 43/35 | Semenyo (Leg Injury), Nunes (injury; doubtful) | Lecomte (Achilles Tendon Injury), Rowe (Hip Injury) | Thomas Bramall |
| 12 | A | Arsenal | 2–2 | 4-2-3-1 | 14/18 | 4/4 | 0/0 | 373/467 | 48/62 | Semenyo (Leg Injury), Cherki (Lack of Fitness; doubtful) | Zubimendi (Hamstring Injury), Rice (Lack of Fitness; doubtful) | John Brooks |
| 13 | H | Leeds United | 2–0 | 4-2-3-1 | 9/13 | 0/0 | 0/0 | 512/471 | 48/55 | — | Bogle (ban (yellows)), Joseph (Knee Injury), Gudmundsson (Back Injury; doubtful) | Chris Kavanagh |
| 14 | A | Brentford | 1–1 | 4-2-3-1 | 15/19 | 1/1 | 0/0 | 405/467 | 44/53 | — | Hickey (Hamstring Injury), Milambo (Cruciate Ligament Injury), Wilson (Foot Injury), Furo (Knee Surgery), Collins (Knee Injury), Henry (Muscle Injury) | Jarred Gillett |
| 15 | H | Chelsea | 3–3 | 4-2-3-1 | 14/9 | 2/4 | 0/0 | 686/328 | 57/43 | Kovačić (Muscle Injury; doubtful) | Anselmino (Knock Injury), Hato (Back Injury), Pedro (Muscle Injury), James (Knee Injury) | Samuel Barrott |
| 16 | H | Hull City | 2–1 | 4-2-3-1 | 11/8 | 1/4 | 0/0 | 803/216 | 68/52 | Kovačić (Muscle Injury) | Matazo (Cruciate Ligament Injury), Stroud (Abdominal Injury), Morita (Muscle Injury), Targett (Ankle Injury), McBurnie (Muscle Injury), Giles (Calf Injury), Iroegbunam (Hamstring Injury) | Simon Hooper |
Per match: fouls 11.2 / 14.2 · yellows 1.38 / 2.50 · reds 1 / 1 (season) · offsides forced 2.0, committed 1.4 · crosses attempted 17.1 / faced 14.5. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (9): xG 2.27 for / 1.29 against per match · Away (7): xG 1.62 / 1.21. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW16 H v Hull City 2–1 (Sat 19 Dec 15:00 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Gianluigi Donnarumma | G | 90 | 6.6 | 0.00 | 0.00 | 0 | 0 | 2 | 0 | 34 |
| Abdukodir Khusanov | D | 90 | 7.1 | 0.01 | 0.04 | 0 | 1 | 9 | 0 | 106 |
| Rúben Dias | D | 83 | 7.8 | 0.00 | 0.19 | 0 | 0 | 5 | 0 | 89 |
| Marc Guéhi | D | 90 | 7.6 | 0.00 | 0.03 | 0 | 0 | 5 | 0 | 113 |
| Joško Gvardiol | D | 90 | 7.1 | 0.23 | 0.54 | 2 | 2 | 2 | 1 | 72 |
| Enzo Fernández | M | 78 | 7.7 | 0.12 | 0.54 | 3 | 3 | 3 | 3 | 87 |
| Elliot Anderson | M | 83 | 8.3 | 0.06 | 0.15 | 1 | 2 | 7 | 1 | 144 |
| Iliman Ndiaye | M | 78 | 7.6 | 0.28 | 0.11 | 2 | 6 | 0 | 3 | 65 |
| Rayan Cherki | M | 84 | 6.9 | 0.17 | 0.14 | 4 | 2 | 0 | 1 | 89 |
| Jérémy Doku | M | 90 | 7.9 | 0.05 | 0.37 | 9 | 2 | 2 | 2 | 78 |
| Erling Haaland | F | 90 | 8.6 | 1.17 | 0.05 | 1 | 5 | 2 | 0 | 36 |
Subs used: Nico O'Reilly (12'), Antoine Semenyo (12'), Matheus Nunes (14'), Ayyoub Bouaddi (14'), Phil Foden (14')
Goals: 42' Erling Haaland (assist Joško Gvardiol) [own]; 76' Erling Haaland (assist Enzo Fernández) [own]; 86' Ilyas Ansah [opp]
Substitutions (own): 78' Nico O'Reilly for Enzo Fernández; 78' Antoine Semenyo for Iliman Ndiaye; 83' Matheus Nunes for Rúben Dias; 83' Ayyoub Bouaddi for Elliot Anderson; 84' Phil Foden for Rayan Cherki
Cards: 35' Sorba Thomas (yellow, opp); 41' Brooke Norton-Cuffy (yellow, opp); 55' Konstantinos Tzolakis (yellow, opp); 65' Rúben Dias (yellow, own); 73' John Egan (yellow, opp)
**Baseline XI change vs GW15 (4-2-3-1 → 4-2-3-1):** in — Iliman Ndiaye, Rayan Cherki; out — Antoine Semenyo, Ayyoub Bouaddi.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 11 | H Fulham | 16' | AGAINST | Rodrigo Muniz | Oscar Bobb | [no Understat] | — |
| 11 | H Fulham | 57' | FOR | Elliot Anderson | — | [no Understat] | — |
| 12 | A Arsenal | 34' | FOR | Erling Haaland | Joško Gvardiol | [no Understat] | — |
| 12 | A Arsenal | 40' | AGAINST | Kai Havertz | Mikel Merino | [no Understat] | — |
| 12 | A Arsenal | 48' | FOR | Enzo Fernández | Ayyoub Bouaddi | [no Understat] | — |
| 12 | A Arsenal | 83' | AGAINST | Jurriën Timber | — | [no Understat] | — |
| 13 | H Leeds United | 28' | FOR | Enzo Fernández | Jérémy Doku | [no Understat] | — |
| 13 | H Leeds United | 40' | FOR | Erling Haaland | Iliman Ndiaye | [no Understat] | — |
| 14 | A Brentford | 45' | FOR | Erling Haaland | — | penalty | — |
| 14 | A Brentford | 88' | AGAINST | Igor Thiago | — | [no Understat] | — |
| 15 | H Chelsea | 20' | AGAINST | Levi Colwill | Pedro Neto | [no Understat] | — |
| 15 | H Chelsea | 52' | FOR | Erling Haaland | Jérémy Doku | [no Understat] | — |
| 15 | H Chelsea | 62' | FOR | Iliman Ndiaye | Elliot Anderson | [no Understat] | — |
| 15 | H Chelsea | 74' | AGAINST | Morgan Rogers | Pedro Neto | [no Understat] | — |
| 15 | H Chelsea | 78' | AGAINST | Cole Palmer | — | [no Understat] | — |
| 15 | H Chelsea | 84' | FOR | Levi Colwill | — | own goal | — |
| 16 | H Hull City | 42' | FOR | Erling Haaland | Joško Gvardiol | [no Understat] | — |
| 16 | H Hull City | 76' | FOR | Erling Haaland | Enzo Fernández | [no Understat] | — |
| 16 | H Hull City | 86' | AGAINST | Ilyas Ansah | — | [no Understat] | — |
Scored 32: open play 16, [no Understat] 10, corner 2, direct FK 1, set piece 1, penalty 1, own goal 1 · Conceded 21: [no Understat] 12, open play 7, own goal 1, penalty 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW14 FOR v Brentford 45' Erling Haaland [pen]: — no commentary line — · before: 45' Fourth official has announced 2 minutes of added time. ‹ 43' Foul by Igor Thiago (Brentford). ‹ 43' Mateo Kovacic (Manchester City) wins a free kick in the defensive half.
- GW14 AG v Brentford 88' Igor Thiago: — no commentary line — · before: 85' Substitution, Brentford. Fábio Carvalho replaces Mikkel Damsgaard. ‹ 83' Attempt saved. Rayan Cherki (Manchester City) left footed shot from the right side of the s ‹ 83' Corner, Manchester City. Conceded by Caoimhín Kelleher.
- GW15 AG v Chelsea 20' Levi Colwill (assist Pedro Neto): — no commentary line — · before: 19' Moisés Caicedo (Chelsea) wins a free kick in the attacking half. ‹ 19' Foul by Enzo Fernández (Manchester City). ‹ 14' Attempt missed. Pedro Neto (Chelsea) left footed shot from outside the box is too high. Ass
- GW15 FOR v Chelsea 52' Erling Haaland (assist Jérémy Doku): — no commentary line — · before: 51' Marco Palestra (Chelsea) wins a free kick in the defensive half. ‹ 51' Foul by Josko Gvardiol (Manchester City). ‹ 48' Emiliano Martínez (Chelsea) wins a free kick in the defensive half.
- GW15 FOR v Chelsea 62' Iliman Ndiaye (assist Elliot Anderson): — no commentary line — · before: 61' Corner, Manchester City. Conceded by Levi Colwill. ‹ 57' Marco Palestra (Chelsea) wins a free kick in the defensive half. ‹ 57' Foul by Josko Gvardiol (Manchester City).
- GW15 AG v Chelsea 74' Morgan Rogers (assist Pedro Neto): — no commentary line — · before: 73' Roméo Lavia (Chelsea) wins a free kick on the left wing. ‹ 73' Foul by Enzo Fernández (Manchester City). ‹ 72' Morgan Rogers (Chelsea) wins a free kick in the defensive half.
- GW15 AG v Chelsea 78' Cole Palmer: — no commentary line — · before: 78' VAR Decision: Goal Manchester City 2-3 Chelsea (Cole Palmer). ‹ 78' Josko Gvardiol (Manchester City) is shown the yellow card for a bad foul. ‹ 76' Substitution, Chelsea. Estêvão replaces Moisés Caicedo.
- GW15 AG v Chelsea 84' Levi Colwill [OG]: — no commentary line —
- GW16 FOR v Hull City 42' Erling Haaland (assist Josko Gvardiol): — no commentary line — · before: 41' Iliman Ndiaye (Manchester City) hits the right post with a right footed shot from the right ‹ 41' Foul by Brooke Norton-Cuffy (Hull City). ‹ 41' Jérémy Doku (Manchester City) wins a free kick on the left wing.
- GW16 FOR v Hull City 76' Erling Haaland (assist Enzo Fernández): — no commentary line — · before: 74' Substitution, Hull City. Mohamed-Ali Cho replaces Matt Crooks. ‹ 73' Regan Slater (Hull City) wins a free kick in the defensive half. ‹ 73' Foul by Enzo Fernández (Manchester City).
- GW16 AG v Hull City 86' Ilyas Ansah: — no commentary line — · before: 84' Foul by Joe Gelhardt (Hull City). ‹ 84' Marc Guéhi (Manchester City) wins a free kick in the defensive half. ‹ 83' Substitution, Hull City. Paddy McNair replaces Brooke Norton-Cuffy.

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW11 H v Fulham 16' Rodrigo Muniz: no structured culprit — reports only
  · GW11 other flags: Nico O'Reilly errorLeadToAShot 1
- GW12 A v Arsenal 40' Kai Havertz: no structured culprit — reports only
- GW12 A v Arsenal 83' Jurriën Timber: no structured culprit — reports only
  · GW12 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Gianluigi Donnarumma, Enzo Fernández [CONFIRMED — SofaScore error flag]
  · GW12 other flags: Abdukodir Khusanov lastManTackle 1
- GW14 A v Brentford 88' Igor Thiago: no structured culprit — reports only
- GW15 H v Chelsea 20' Levi Colwill: no structured culprit — reports only
- GW15 H v Chelsea 74' Morgan Rogers: no structured culprit — reports only
- GW15 H v Chelsea 78' Cole Palmer: no structured culprit — reports only
  · GW15 other flags: Marc Guéhi errorLeadToAShot 1
- GW16 H v Hull City 86' Ilyas Ansah: Gianluigi Donnarumma error leading to the goal [CONFIRMED — SofaScore error flag]
  · GW16 other flags: Enzo Fernández errorLeadToAShot 1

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

**Corners (E10 data layer):** observed takers GW1–16 [CONFIRMED — LiveScore Block L, 80 corners; side L/R as LiveScore records it; foot from SofaScore]: Enzo Fernandez 33 (29L/4R, 7 short, right foot); Rayan Cherki 17 (6L/11R, 10 short, both foot); Elliot Anderson 16 (10L/6R, 1 short, right foot); Phil Foden 13 (3L/10R, 1 short, left foot). First contact on corners that ended in a shot (Understat) — for: Elliot Anderson 5, Marc Guehi 3 (2 headed) — 1 goal, Erling Haaland 3, Nico O&#039;Reilly 2 (2 headed), Rúben Dias 2 (1 headed) · against (who beat them): Bobby Thomas 3 (3 headed), Harry Maguire 1 (1 headed), Kevin Danso 1 (1 headed), Trai Hume 1 (1 headed), Alexis Mac Allister 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 42.9 (rank 5 of 20, 1 = highest line) · block length 19.8 (rank 5, 1 = most compact) · width 63.2. Per match: GW11 H v Fulham 4-2-3-1: back line 41, front 71, length 30, width 65 (58% poss); GW12 A v Arsenal 4-2-3-1: back line 40, front 57, length 16, width 55 (44% poss); GW13 H v Leeds United 4-2-3-1: back line 37, front 44, length 6, width 61 (51% poss); GW14 A v Brentford 4-2-3-1: back line 39, front 57, length 18, width 56 (46% poss); GW15 H v Chelsea 4-2-3-1: back line 44, front 61, length 18, width 62 (68% poss); GW16 H v Hull City 4-2-3-1: back line 45, front 67, length 23, width 61 (78% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 2.64/match and 2.0 pts/match v 1.83 and 1.9 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW5 H v Sunderland 5–3, xG 2.82, box shots 12, poss 55%; GW7 H v Ipswich Town 3–2, xG 3.35, box shots 15, poss 70%; GW10 A v Nottingham Forest 1–3, xG 1.76, box shots 10, poss 78%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Cherki 4, Foden 2, Guehi 2** · FPL editorial order: Cherki #1, Foden #2, Enzo #3
- Direct free-kick shooters: **Fernández 2** · FPL order: Cherki #1, Foden #2, Enzo #3
- Penalties taken: **—** · FPL order: Haaland #1, Semenyo #2, Doku #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Cherki 2, Fernández 1, Foden 1**
- Corner targets (headed shots from corners): **O&#039;Reilly 2, Guehi 2, Dias 1, Gvardiol 1** · corner shots 23

**Through-ball suppliers (Block P, PL/Opta, season):** Rayan Cherki 9 (1.17/90, percentile 99, 690 min); Phil Foden 6 (1.08/90, percentile 98, 498 min); Jérémy Doku 8 (0.86/90, percentile 97, 839 min); Enzo Fernández 7 (0.62/90, percentile 94, 1013 min); Antoine Semenyo 3 (0.38/90, percentile 84, 704 min); Josko Gvardiol 4 (0.33/90, percentile 82, 1098 min); Ayyoub Bouaddi 2 (0.32/90, percentile 82, 566 min); Elliot Anderson 4 (0.28/90, percentile 75, 1306 min) · club total 55 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 370 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 8.21, field tilt 80.1, possession 65.7%, box entries 19, direct speed 1.7, SCA 26; GW2: PPDA 7.35, field tilt 77.1, possession 71.9%, box entries 19, direct speed 1.29, SCA 36; GW3: PPDA 5.93, field tilt 71.6, possession 77.2%, box entries 12, direct speed 1.49, SCA 30; GW4: PPDA 13.25, field tilt 29.8, possession 45%, box entries 8, direct speed 1.93, SCA 12; GW5: PPDA 11.58, field tilt 59.3, possession 55.2%, box entries 12, direct speed 1.98, SCA 32; GW6: PPDA 9.48, field tilt 64.7, possession 64.6%, box entries 13, direct speed 1.98, SCA 30; GW7: PPDA 9.75, field tilt 76.8, possession 69.5%, box entries 21, direct speed 1.23, SCA 37; GW8: PPDA 8.32, field tilt 79.6, possession 62.7%, box entries 31, direct speed 1.57, SCA 30; GW9: PPDA 10.12, field tilt 76.5, possession 62%, box entries 27, direct speed 1.89, SCA 41; GW10: PPDA 9.88, field tilt 74.4, possession 77.5%, box entries 16, direct speed 1.53, SCA 24; GW11: PPDA 10.03, field tilt 66.9, possession 58.9%, box entries 18, direct speed 1.92, SCA 29; GW12: PPDA 10.81, field tilt 45.7, possession 44%, box entries 13, direct speed 2.14, SCA 26; GW13: PPDA 11.82, field tilt 57.4, possession 51.6%, box entries 12, direct speed 2.09, SCA 20; GW14: PPDA 9.67, field tilt 51, possession 45.8%, box entries 9, direct speed 1.97, SCA 29; GW15: PPDA 6.79, field tilt 74.6, possession 68.1%, box entries 21, direct speed 1.11, SCA 30

**Zone 14 (C13, SofaScore heat-map points, 16 league matches):** for 36.2/match (rank 5 of 20) · conceded 20.2/match (rank 20 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 9.9/match · allowed 4.5/match · PPDA 8.8. Per match for/allowed: GW3 6/2; GW4 2/12; GW5 12/9; GW6 11/3; GW7 12/2; GW8 11/4 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Gianluigi Donnarumma (16, 3/3)
- DEF: Marc Guéhi (15, 3/3), Rúben Dias (14, 3/3), Abdukodir Khusanov (12, 2/3), Joško Gvardiol (11, 2/3)
- MID: Elliot Anderson (15, 3/3), Enzo Fernández (14, 3/3), Iliman Ndiaye (13, 2/3), Jérémy Doku (13, 2/3), Ayyoub Bouaddi (8, 1/3)
- FWD: Erling Haaland (16, 3/3)
- Contested slots: none · Excluded (FPL flag): none
- Absent last match (E12, SofaScore list): Kovačić (Muscle Injury)
- Substitutions this season (C3): GW14 77' Nico O'Reilly→Rayan Cherki TACTICAL; GW14 66' Enzo Fernández→Joško Gvardiol TACTICAL; GW14 66' Antoine Semenyo→Jérémy Doku TACTICAL; GW14 55' Mateo Kovačić→Ayyoub Bouaddi INJURY [CONFIRMED: SofaScore flag + LiveScore 'injury']; GW14 55' Iliman Ndiaye→Phil Foden TACTICAL; GW15 82' Ayyoub Bouaddi→Rayan Cherki CHASING; GW15 46' Antoine Semenyo→Iliman Ndiaye HALF-TIME; GW16 84' Rayan Cherki→Phil Foden GAME-STATE; GW16 83' Rúben Dias→Matheus Nunes CARD-RISK; GW16 83' Elliot Anderson→Ayyoub Bouaddi GAME-STATE; GW16 78' Enzo Fernández→Nico O'Reilly GAME-STATE; GW16 78' Iliman Ndiaye→Antoine Semenyo GAME-STATE

### First-choice players and absences (F14) — generated 2026-12-22 07:41 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Gianluigi Donnarumma | start weight 16 | OK | a | — | — |
| CB | Marc Guéhi | start weight 15 | OK | a 100% | Abdukodir Khusanov | — |
| CB | Rúben Dias | start weight 14 | OK | a | Abdukodir Khusanov | — |
| xGI #1 | Erling Haaland | xGI 13.74 | OK | a 100% | Enzo Fernández | — |
| xGI #2 | Iliman Ndiaye | xGI 4.90 | OK | a | Enzo Fernández | — |
| Penalties #1 (FPL) | Haaland | FPL order | OK | a 100% | Semenyo | — |
| Direct FK #1 (FPL) | Cherki | FPL order | OK | a | Foden | — |
| Corners (observed) | Enzo Fernandez | 33 corners taken | OK | a | Rayan Cherki | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 H Bournemouth: Iliman Ndiaye (not signed yet) · GW2 A Crystal Palace: Iliman Ndiaye (not signed yet) · GW3 H Coventry City: all started · GW4 A Manchester United: Iliman Ndiaye (did not start) · GW5 H Sunderland: all started · GW6 A Liverpool FC: all started · GW7 H Ipswich Town: all started · GW8 A Aston Villa: all started · GW9 H Brighton & Hove Albion: Marc Guéhi (did not start) · GW10 A Nottingham Forest: all started · GW11 H Fulham: all started · GW12 A Arsenal: Rúben Dias (did not start) · GW13 H Leeds United: Rúben Dias (did not start) · GW14 A Brentford: all started · GW15 H Chelsea: Iliman Ndiaye (did not start) · GW16 H Hull City: all started

### Next fixtures (all competitions)
- Sat 26 Dec 20:00 UTC · Premier League R17 · A v Newcastle United
- Tue 29 Dec 20:15 UTC · Premier League R18 · A v Everton
- Sun 03 Jan 16:30 UTC · Premier League R19 · H v Tottenham Hotspur
- Wed 06 Jan 20:15 UTC · Premier League R20 · A v Leeds United
- Sat 09 Jan 20:00 UTC · FA Cup R3 · A v Exeter City
- Tue 12 Jan 15:00 UTC · EFL Cup R28 · A v Everton

### FPL availability flags (players with league minutes this season)
Kovačić — Unspecified injury - Unknown return date (0%)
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
- GW14 A Brentford 1–1 · xG 2.37–2.22 · poss 46% · 4-2-3-1 · scorers: Erling Haaland 45'
- GW15 H Chelsea 3–3 · xG 3.12–1.51 · poss 68% · 4-2-3-1 · scorers: Erling Haaland 52', Iliman Ndiaye 62', Levi Colwill 84'
- GW16 H Hull City 2–1 · xG 2.19–0.42 · poss 78% · 4-2-3-1 · scorers: Erling Haaland 42', Erling Haaland 76'
### Corner takers observed (LiveScore Block L)
- Enzo Fernandez: 33 corners (29 left, 4 right, 7 short)
- Rayan Cherki: 17 corners (6 left, 11 right, 10 short)
- Elliot Anderson: 16 corners (10 left, 6 right, 1 short)
- Phil Foden: 13 corners (3 left, 10 right, 1 short)
- Iliman Ndiaye: 1 corners (0 left, 1 right, 1 short)
