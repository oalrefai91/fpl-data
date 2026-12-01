# Tottenham Hotspur — data doc
*Feeder-written (2026-12-01 07:47 UTC); do not edit. Narrative: `profiles/teams/tottenham.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-01 07:47 UTC)
**Manager:** Roberto De Zerbi · **Venue:** Tottenham Hotspur Stadium · **SofaScore:** https://www.sofascore.com/football/team/tottenham-hotspur/33 · **FPL code:** TOT
**Table:** 8th, 18 pts (5W 3D 4L, GF 14 GA 11) · Home 9th (3-1-2, 9:6) · Away 9th (2-2-2, 5:5)
**Standing context (F15):** 26 league games left · points v 4th -4, v 5th -3, v 17th (last safe) +7, v 18th +9 · goal difference +3
**Suspension watch (D7, all players of the club):** Van de Ven — 🟨 **ONE FROM A BAN** (4/5 before GW19); Gallagher — 🟨 2 from a ban (3/5); Fernandes — 🟨 2 from a ban (3/5) [FPL]
**Goal timing & game state (F17, 12 league matches):** goals after 75′ — for 6/14 (43%), against 2/11 (18%) · scored first 5, conceded first 5 (42% of matches), goalless 2 · points from losing positions 1 of 15 (5 matches behind at some point) · points from winning positions 15 of 15 (5 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Van Hecke (DEF) 8.1/90, hit 4/12; Fernandes (MID) 11.9/90, hit 3/12; Tonali (MID) 8.9/90, hit 3/11; Bentancur (MID) 14.2/90, hit 2/8; Senesi (DEF) 10.7/90, hit 2/3; Gray (MID) 8.6/90, hit 2/11
**Manager tenure (F13, SofaScore):** Roberto De Zerbi since 31 Mar 2026 · 21 matches in charge, all competitions (9W 5D 7L) · 12 league matches this season · contract to 30 Jun 2031 · previous club Olympique de Marseille · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Arsenal — last 4: Feb 2026 Premier League Tottenham Hotspur 1–4 Arsenal (yellows 2–1, xG 0.70–2.07); Nov 2025 Premier League Arsenal 4–1 Tottenham Hotspur (yellows 1–3, xG 1.93–0.07); Jan 2025 Premier League Arsenal 2–1 Tottenham Hotspur (yellows 3–1, xG 1.45–0.78); Sep 2024 Premier League Tottenham Hotspur 0–1 Arsenal (yellows 5–3, xG 0.71–0.74) · 19 yellows in 4 | v Chelsea — last 4: Oct 2026 Premier League Chelsea 0–2 Tottenham Hotspur (yellows 4–3, reds 1–0, xG 0.47–0.74); May 2026 Premier League Chelsea 2–1 Tottenham Hotspur (yellows 4–3, xG 0.63–1.27); Nov 2025 Premier League Tottenham Hotspur 0–1 Chelsea (yellows 4–2, xG 0.12–3.68); Apr 2025 Premier League Chelsea 1–0 Tottenham Hotspur (yellows 5–5, xG 1.10–0.87) · 30 yellows in 4
**Archetype (F5):** used **?** — no code — gap — only 2 of the last 6 GWs have PPDA and possession (needs 3) · signals, last 6 league matches: possession 68.8%, PPDA 7.3 (Understat, 2 matches; lower = harder press), opponent offsides forced 1.3/match (line height), fast breaks 0.3/match (season), both sides' xG 2.39/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 19 (permanent 10, loan 2, free 0, loan returns 7) · out 19 · flags: Martin Dúbravka arrived 01 Jul, 0 league starts since — role security low (FPL-owned ≥ 1% or tracked) — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 12 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 16.46 | 14 | Big chances against | 19 | 2 |
| xGOT | 18.37 | 5 | Box shots against | 97 | 7 |
| xA | 12.66 | 7 | Corners against | 48 | 3 |
| Shots | 182 | 5 | Crosses faced | 178 | 3 |
| SoT | 56 | 8 | Dribbled past | 82 | 8 |
| Big chances | 28 | 12 | Errors→shot | 12 | 15 |
| Shots in box | 117 | 6 | GK goals prevented | -0.89 | 11 |
| Corners | 88 | 1 | Clearances | 245 | 18 |
| Crosses | 271 | 1 | Tackles | 204 | 6 |
| Fast breaks | 4 | 20 | Interceptions | 84 | 18 |
| FK shots | 8 | 3 | Def. contributions | 579 | 18 |
| Possession % | 63.83 | 1 | Aerial % | 52.32 | 6 |
| Pass % | 88.71 | 1 | Duel % | 49.34 | 12 |
| Long balls | 298 | 20 | Fouls | 165 | 17 |
| Dribbles | 115 | 2 | Yellows | 22 | 6 |
| Shots against | 143 | 6 | Km covered | 1370 | 12 |
| SoT against | 39 | 3 | Sprints | 1326 | 10 |
Per match: xG 1.37 · xGOT 1.53 · shots 15.2 · shots against 11.9 · big chances 2.3 for / 1.6 against · corners 7.3 / 4.0 · crosses 22.6 / 14.8 · possession 63.8%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7 | H | Coventry City | 3–1 | 0.86/0.98 | 0.77/1.14 | 65 | 16/12 | 5/1 | 10/11 | 4/4 | 0/1 | 4/4 | 25/4 v 21/6 | 1/6 |
| 8 | A | Chelsea | 2–0 | 0.74/0.98 | 0.47/0.46 | 69 | 15/7 | 4/4 | 8/6 | 7/2 | 1/1 | 6/4 | 15/3 v 12/1 | 2/1 |
| 9 | H | Crystal Palace | 2–0 | 3.47/— | 0.14/— | 79 | 34/2 | 9/1 | 24/1 | 13/1 | 6/0 | 19/0 | 39/10 v 2/0 | 1/2 |
| 10 | A | Leeds United | 0–1 | 0.72/— | 1.96/— | 62 | 7/16 | 4/4 | 5/11 | 0/4 | 1/4 | 4/6 | 24/6 v 30/5 | 2/1 |
| 11 | H | Ipswich Town | 2–0 | 2.65/— | 0.47/— | 62 | 17/11 | 8/3 | 15/5 | 3/8 | 3/0 | 8/6 | 19/6 v 14/3 | 2/1 |
| 12 | A | Sunderland | 2–0 | 1.40/— | 0.71/— | 76 | 10/7 | 4/1 | 5/5 | 0/3 | 2/1 | 5/1 | 15/4 v 13/2 | 0/3 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7 | H | Coventry City | 3–1 | 3-1-4-2 | 15/14 | 1/3 | 0/0 | 566/290 | 58/42 | Bentancur (ban (red)), Bergvall (Physical Discomfort), Mudryk (Ankle Injury), Porro (Hamstring Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury), Udogie (Physical Discomfort; doubtful) | Amenda (Calf Injury), Wright (Muscle Injury), Eccles (Knock Injury), Woolfenden (Knee Injury) | Andy Madley |
| 8 | A | Chelsea | 2–0 | 4-2-3-1 | 14/14 | 3/4 | 0/1 | 654/288 | 58/37 | Bentancur (ban (red)), Bergvall (Physical Discomfort), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury), Udogie (Physical Discomfort; doubtful), Adarabioyo (Physical Discomfort; doubtful) | Martínez (Broken Jaw), Chavarría (Knock Injury), James (Knee Injury), Pedro (Muscle Injury; doubtful) | Chris Kavanagh |
| 9 | H | Crystal Palace | 2–0 | 4-2-3-1 | 8/10 | 1/1 | 0/1 | 815/223 | 103/26 | Bentancur (ban (red)), Bergvall (Physical Discomfort), Mudryk (Ankle Injury), Sávio (Muscle Injury), Adarabioyo (Physical Discomfort), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury) | Riad (Knee Injury), Sarr (Groin Injury), Tomiyasu (Calf Injury) | Michael Oliver |
| 10 | A | Leeds United | 0–1 | 4-3-3 | 16/11 | 3/2 | 0/0 | 531/311 | 61/54 | Bergvall (Physical Discomfort), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury) | Joseph (Knee Injury), Stach (Foot Injury; doubtful) | John Brooks |
| 11 | H | Ipswich Town | 2–0 | 4-2-3-1 | 17/17 | 4/1 | 0/0 | 591/354 | 68/39 | Tel (Hamstring Injury), Mudryk (Ankle Injury), Adarabioyo (Knock Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury) | — | Robert Jones |
| 12 | A | Sunderland | 2–0 | 4-2-3-1 | 13/10 | 2/2 | 0/1 | 725/216 | 98/49 | Tel (Hamstring Injury), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury), Bergvall (Illness; doubtful), Adarabioyo (Knock Injury; doubtful) | Danso (club decision), Brobbey (Physical Discomfort), Ballard (Hamstring Injury), Xhaka (Muscle Injury), Diarra (Muscle Injury), Mundle (Knee Injury), Alderete (Illness; doubtful) | Peter Bankes |
Per match: fouls 13.8 / 13.2 · yellows 1.83 / 2.17 · reds 1 / 3 (season) · offsides forced 1.6, committed 2.3 · crosses attempted 22.6 / faced 14.8. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (6): xG 1.72 for / 0.73 against per match · Away (6): xG 1.02 / 1.46. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW12 A v Sunderland 2–0 (Sun 29 Nov 14:05 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Antonín Kinský | G | 90 | 7.4 | 0.00 | 0.00 | 0 | 0 | 0 | 0 | 39 |
| Archie Gray | D | 90 | 7.6 | 0.00 | 0.55 | 1 | 0 | 9 | 0 | 57 |
| Jan Paul van Hecke | D | 90 | 9.4 | 0.02 | 0.11 | 0 | 1 | 9 | 0 | 152 |
| Micky van de Ven | D | 90 | 7.5 | 0.03 | 0.06 | 1 | 1 | 5 | 0 | 124 |
| Andy Robertson | D | 89 | 7.5 | 0.00 | 0.52 | 1 | 0 | 3 | 4 | 109 |
| Sandro Tonali | M | 89 | 7 | 0.59 | 0.16 | 3 | 1 | 4 | 2 | 69 |
| Rodrigo Bentancur | M | 90 | 7 | 0.10 | 0.03 | 1 | 1 | 3 | 0 | 76 |
| Mohammed Kudus | M | 76 | 7 | 0.02 | 0.09 | 0 | 1 | 1 | 2 | 63 |
| James Maddison | M | 71 | 9.2 | 0.55 | 0.04 | 0 | 3 | 2 | 3 | 60 |
| Omar Marmoush | M | 71 | 7 | 0.02 | 0.08 | 0 | 1 | 1 | 0 | 57 |
| Dominic Solanke | F | 90 | 6.7 | 0.06 | 0.00 | 0 | 1 | 3 | 0 | 24 |
Subs used: Conor Gallagher (19'), Luca Williams-Barnett (19'), Dejan Kulusevski (14'), Destiny Udogie (1'), Mateus Fernandes (1')
Goals: 35' James Maddison (assist Andy Robertson) [own]; 70' James Maddison [own]
Substitutions (own): 71' Luca Williams-Barnett for Omar Marmoush; 71' Conor Gallagher for James Maddison; 76' Dejan Kulusevski for Mohammed Kudus; 90' Destiny Udogie for Andy Robertson; 90' Mateus Fernandes for Sandro Tonali
Cards: 12' Thomas Meunier (red, opp); 23' Micky van de Ven (yellow, own); 61' Rodrigo Bentancur (yellow, own); 64' Enzo Le Fée (yellow, opp); 66' Trai Hume (yellow, opp)
**Baseline XI change vs GW11 (4-2-3-1 → 4-2-3-1):** in — Andy Robertson, Archie Gray, Micky van de Ven, Omar Marmoush, Rodrigo Bentancur, Sandro Tonali; out — Conor Gallagher, Destiny Udogie, Luca Williams-Barnett, Marcos Senesi, Mateus Fernandes, Pedro Porro.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 7 | H Coventry City | 14' | FOR | James Maddison | Mohammed Kudus | open play | 0.03 |
| 7 | H Coventry City | 49' | AGAINST | Jack Rudoni | Brandon Thomas-Asante | open play | 0.56 |
| 7 | H Coventry City | 58' | FOR | Omar Marmoush | Andy Robertson | open play | 0.03 |
| 7 | H Coventry City | 90' | FOR | Ben Davies | Dominic Solanke | open play | 0.07 |
| 8 | A Chelsea | 77' | FOR | Mike Penders | — | own goal | — |
| 8 | A Chelsea | 87' | FOR | Mathys Tel | — | open play | 0.03 |
| 9 | H Crystal Palace | 25' | FOR | Archie Gray | Mohammed Kudus | [no Understat] | — |
| 9 | H Crystal Palace | 73' | FOR | Jan Paul van Hecke | — | [no Understat] | — |
| 10 | A Leeds United | 79' | AGAINST | Noah Okafor | — | [no Understat] | — |
| 11 | H Ipswich Town | 15' | FOR | Luca Williams-Barnett | Pedro Porro | [no Understat] | — |
| 11 | H Ipswich Town | 51' | FOR | Dominic Solanke | Luca Williams-Barnett | [no Understat] | — |
| 12 | A Sunderland | 35' | FOR | James Maddison | Andy Robertson | [no Understat] | — |
| 12 | A Sunderland | 70' | FOR | James Maddison | — | [no Understat] | — |
Scored 14: open play 6, [no Understat] 6, set piece 1, own goal 1 · Conceded 11: open play 8, corner 2, [no Understat] 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW10 AG v Leeds United 79' Noah Okafor: G O O O O O A A L - Noah Okafor finds the net with the right foot! · before: 79' Rodrigo Bentancur relieves the pressure with a clearance ‹ 78' Safe hands from Antonin Kinsky as he comes out and claims the ball ‹ 78' Rodrigo Bentancur from Tottenham intercepts a cross aimed towards the box.
- GW11 FOR v Ipswich Town 15' Luca Williams-Barnet (assist Pedro Porro): — no commentary line — · before: 14' Corner, Tottenham Hotspur. Conceded by Leif Davis. ‹ 14' Attempt saved. Dominic Solanke (Tottenham Hotspur) header from the centre of the box is sav ‹ 13' Foul by Zian Flemming (Ipswich Town).
- GW11 FOR v Ipswich Town 51' Dominic Solanke: — no commentary line — · before: 50' Zian Flemming (Ipswich Town) wins a free kick in the defensive half. ‹ 50' Foul by Conor Gallagher (Tottenham Hotspur). ‹ 49' Corner, Tottenham Hotspur. Conceded by Leif Davis.
- GW12 FOR v Sunderland 35' James Maddison (assist Andy Robertson): — no commentary line — · before: 34' Attempt missed. Noah Sadiki (Sunderland) left footed shot from the left side of the box is  ‹ 32' Attempt missed. Micky van de Ven (Tottenham Hotspur) left footed shot from outside the box  ‹ 26' Attempt missed. Jan Paul van Hecke (Tottenham Hotspur) right footed shot from outside the b
- GW12 FOR v Sunderland 70' James Maddison: — no commentary line — · before: 69' Delay over. They are ready to continue. ‹ 69' Substitution, Sunderland. Chris Rigg replaces Enzo Le Fée because of an injury. ‹ 68' Delay in match because of an injury Enzo Le Fée (Sunderland).

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW7 H v Coventry City 49' Jack Rudoni: no structured culprit — reports only
  · GW7 other flags: Micky van de Ven lastManTackle 1
- GW10 A v Leeds United 79' Noah Okafor: no structured culprit — reports only
  · GW10 other flags: Dominic Solanke clearanceOffLine 1; Conor Gallagher errorLeadToAShot 1; Micky van de Ven errorLeadToAShot 1

### xG by situation (E5, Understat, 8 matches: GW1, 2, 3, 4, 5, 6, 7, 8)
| Situation | Shots for | xG for | Goals for | Shots against | xG against | Goals against |
|---|---|---|---|---|---|---|
| open play | 82 | 7.04 | 6 | 80 | 8.22 | 8 |
| corner | 23 | 1.70 | 0 | 20 | 2.42 | 2 |
| set piece | 4 | 0.74 | 1 | 5 | 0.27 | 0 |
| direct FK | 6 | 0.36 | 0 | 2 | 0.10 | 0 |
| penalty | 0 | 0.00 | 0 | 1 | 0.76 | 0 |
Totals per match: xG 1.23 (npxG 1.23) for, xGA 1.47 (np 1.38) against · dead-ball share of xG 28% for, 30% against · penalties won 0, conceded 1 (E9; includes missed).

**Corner shot zones (E6, Understat; lane from the attacking team's view, side of delivery not published):** for — 23 shots, xG 1.70, 0 goals, headed 7: 6-yard box, central 3 shots, xG 0.97, 0 goals; penalty area, left 4 shots, xG 0.19, 0 goals; penalty area, central 3 shots, xG 0.18, 0 goals · against — 20 shots conceded, xG 2.42, 2 goals, headed 7: 6-yard box, central 6 shots, xG 1.93, 2 goals; penalty area, central 4 shots, xG 0.26, 0 goals; penalty area, right 3 shots, xG 0.07, 0 goals. Delivery type (in/out-swinging) and first-contact winner are video items — see the narrative Set pieces block.

**Set-piece defending (F10, 8 league matches):** corners faced 35 · corner shots conceded 20 (headed 7), xG 2.42, goals 2 · xG per corner faced 0.069 (rank 3 of 20, 1 = weakest) · weak zone: six-yard box (1.93 xG, 80% of theirs v 65% league) · signal: **WEAK — positive pairing for opposing aerial targets** [DERIVED] · scheme: not recorded  (claude/set-piece-takers.md)

**Corners (E10 data layer):** observed takers GW1–12 [CONFIRMED — LiveScore Block L, 56 corners; side L/R as LiveScore records it; foot from SofaScore]: Mateus Fernandes 11 (11L/0R, 3 short, right foot); Savio 10 (1L/9R, 3 short, left foot); Mathys Tel 7 (7L/0R, 3 short, right foot); Mohammed Kudus 7 (0L/7R, 3 short, left foot). First contact on corners that ended in a shot (Understat) — for: Sandro Tonali 4, Jan Paul van Hecke 3 (2 headed), Micky van de Ven 3 (2 headed), Mohammed Kudus 3, Dominic Solanke 2 (2 headed) · against (who beat them): Yoane Wissa 2 (1 headed) — 1 goal, Murillo 2, Nathan Collins 1 (1 headed), Dango Ouattara 1 (1 headed), Kristoffer Ajer 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 45.7 (rank 2 of 20, 1 = highest line) · block length 18.5 (rank 2, 1 = most compact) · width 64.3. Per match: GW7 H v Coventry City 3-1-4-2: back line 48, front 58, length 10, width 66 (65% poss); GW8 A v Chelsea 4-2-3-1: back line 36, front 64, length 28, width 67 (69% poss); GW9 H v Crystal Palace 4-2-3-1: back line 57, front 66, length 9, width 62 (79% poss); GW10 A v Leeds United 4-3-3: back line 43, front 59, length 16, width 64 (62% poss); GW11 H v Ipswich Town 4-2-3-1: back line 44, front 71, length 28, width 63 (62% poss); GW12 A v Sunderland 4-2-3-1: back line 51, front 60, length 9, width 74 (76% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 1.70/match and 2.3 pts/match v 1.26 and 1.2 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW3 A v Nottingham Forest 0–0, xG 1.06, box shots 8, poss 59%; GW11 H v Ipswich Town 2–0, xG 2.65, box shots 15, poss 62%; GW12 A v Sunderland 2–0, xG 1.40, box shots 5, poss 76%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Sávio 3, Robertson 2, Fernandes 2** · FPL editorial order: Pedro Porro #1, Sávio #2, Tel #3
- Direct free-kick shooters: **Tel 2, Marmoush 1, Maddison 1** · FPL order: Pedro Porro #1, Xavi #2, Tel #3
- Penalties taken: **—** · FPL order: Solanke #1, Marmoush #2, Kudus #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Robertson 2, Porro 1**
- Corner targets (headed shots from corners): **Hecke 2, Ven 2, Solanke 2, Tel 1** · corner shots 23
- **DISAGREEMENT:** observed corner taker Sávio (3) v FPL #1 Pedro Porro — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Conor Gallagher 3 (0.63/90, percentile 96, 426 min); Sandro Tonali 6 (0.56/90, percentile 93, 968 min); Andy Robertson 4 (0.47/90, percentile 89, 768 min); Pedro Porro 2 (0.42/90, percentile 86, 424 min); Jan Paul van Hecke 4 (0.33/90, percentile 81, 1080 min); James Maddison 1 (0.27/90, percentile 76, 330 min) · club total 24 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 345 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 7.42, field tilt 55.1, possession 58.8%, box entries 13, direct speed 1.95, SCA 18; GW2: PPDA 9.4, field tilt 65.8, possession 57.5%, box entries 15, direct speed 2.14, SCA 33; GW3: PPDA 9.26, field tilt 58.4, possession 58.5%, box entries 10, direct speed 1.91, SCA 19; GW4: PPDA 8, field tilt 69.5, possession 62%, box entries 13, direct speed 1.5, SCA 28; GW5: PPDA 5.79, field tilt 75.2, possession 63.6%, box entries 17, direct speed 1.84, SCA 39; GW6: PPDA 7.75, field tilt 53.9, possession 50.4%, box entries 14, direct speed 2.16, SCA 21; GW7: PPDA 6.44, field tilt 68.1, possession 65.4%, box entries 15, direct speed 2.11, SCA 31; GW8: PPDA 6.91, field tilt 60.4, possession 68%, box entries 13, direct speed 2.32, SCA 29; GW9: PPDA 5.06, field tilt 95.4, possession 79.1%, box entries 33, direct speed 1.73, SCA 62; GW10: PPDA 8.12, field tilt 60, possession 60.6%, box entries 9, direct speed 2.46, SCA 14; GW11: PPDA 7.43, field tilt 59.3, possession 62.3%, box entries 18, direct speed 2.19, SCA 34; GW12: PPDA 7.3, field tilt 83.1, possession 75.5%, box entries 20, direct speed 1.83, SCA 18

**Zone 14 (C13, SofaScore heat-map points, 12 league matches):** for 45.4/match (rank 1 of 20) · conceded 24.8/match (rank 16 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 7.0/match · allowed 8.1/match · PPDA 7.8. Per match for/allowed: GW3 3/6; GW4 7/8; GW5 12/4; GW6 9/8; GW7 5/11; GW8 6/7 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Antonín Kinský (16, 3/3)
- DEF: Jan Paul van Hecke (16, 3/3), Micky van de Ven (12, 2/3), Andy Robertson (11, 2/3), Pedro Porro (8, 2/3)
- MID: Mohammed Kudus (13, 3/3), Sandro Tonali (13, 2/3), Archie Gray (11, 2/3), Mateus Fernandes (10, 2/3), James Maddison (8, 2/3)
- FWD: Omar Marmoush (12, 2/3)
- Contested slots: F Omar Marmoush 12 v Dominic Solanke 11 · Excluded (FPL flag): none
- Absent last match (E12, SofaScore list): Tel (Hamstring Injury), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury), Bergvall (Illness; doubtful), Adarabioyo (Knock Injury; doubtful)
- Substitutions this season (C3): GW10 65' Pedro Porro→Conor Gallagher CARD-RISK; GW10 43' Mathys Tel→Dominic Solanke INJURY [CONFIRMED: SofaScore flag + LiveScore 'injury']; GW11 90' Sávio→Archie Gray INJURY [CONFIRMED: SofaScore flag + LiveScore 'injury']; GW11 79' Destiny Udogie→Andy Robertson GAME-STATE; GW11 64' Dominic Solanke→Omar Marmoush GAME-STATE; GW11 64' Luca Williams-Barnett→Sávio CARD-RISK; GW11 64' James Maddison→Lucas Bergvall CARD-RISK; GW12 90' Andy Robertson→Destiny Udogie LATE; GW12 90' Sandro Tonali→Mateus Fernandes LATE; GW12 76' Mohammed Kudus→Dejan Kulusevski GAME-STATE; GW12 71' Omar Marmoush→Luca Williams-Barnett GAME-STATE; GW12 71' James Maddison→Conor Gallagher GAME-STATE

### First-choice players and absences (F14) — generated 2026-12-01 07:47 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Antonín Kinský | start weight 16 | OK | a | — | — |
| CB | Jan Paul van Hecke | start weight 16 | OK | a 100% | Marcos Senesi | — |
| CB | Micky van de Ven | start weight 12 | OK | a 100% | Marcos Senesi | — |
| xGI #1 | Dominic Solanke | xGI 3.45 | OK | a | Mohammed Kudus | — |
| xGI #2 | Jan Paul van Hecke | xGI 2.69 | OK | a 100% | Mohammed Kudus | — |
| Penalties #1 (FPL) | Solanke | FPL order | OK | a | Marmoush | — |
| Direct FK #1 (FPL) | Pedro Porro | FPL order | OK | a 100% | Marmoush | — |
| Corners (observed) | Mateus Fernandes | 11 corners taken | OK | a | Savio | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 A Brentford: Micky van de Ven (Physical Discomfort), Dominic Solanke (did not start) · GW2 H Newcastle United: Dominic Solanke (did not start) · GW3 A Nottingham Forest: Dominic Solanke (did not start) · GW4 H Everton: all started · GW5 H Aston Villa: all started · GW6 A Manchester United: Micky van de Ven (did not start) · GW7 H Coventry City: all started · GW8 A Chelsea: Dominic Solanke (did not start) · GW9 H Crystal Palace: all started · GW10 A Leeds United: Dominic Solanke (did not start) · GW11 H Ipswich Town: Micky van de Ven (did not start) · GW12 A Sunderland: all started

### Next fixtures (all competitions)
- Thu 03 Dec 20:00 UTC · Premier League R13 · H v Fulham
- Sun 06 Dec 16:30 UTC · Premier League R14 · H v Arsenal
- Mon 14 Dec 20:00 UTC · Premier League R15 · A v Hull City
- Sat 19 Dec 17:30 UTC · Premier League R16 · A v Liverpool FC
- Sat 26 Dec 15:00 UTC · Premier League R17 · H v Bournemouth
- Tue 29 Dec 19:30 UTC · Premier League R18 · H v Brighton & Hove Albion

### FPL availability flags (players with league minutes this season)
Tosin — Calf injury - 75% chance of playing (75%); Sávio — Hamstring injury - Unknown return date (0%); Tel — Ankle injury - Expected back 6 Dec (0%); Bergvall — Illness - 75% chance of playing (75%); Moore — Has joined FC Köln on loan for the rest of the season (0%); Richarlison — not included in squad. (0%); Mudryk — Ankle injury - Unknown return date (0%)
<!-- AUTO:END -->
### Match-log facts (FX-09, one line per league match)
- GW1 A Brentford 0–3 · xG 0.57–3.87 · poss 60% · 4-2-3-1 · scorers: none
- GW2 H Newcastle United 0–2 · xG 1.12–0.72 · poss 58% · 4-2-3-1 · scorers: none
- GW3 A Nottingham Forest 0–0 · xG 1.06–0.92 · poss 59% · 4-2-3-1 · scorers: none
- GW4 H Everton 0–0 · xG 0.69–1.11 · poss 62% · 4-2-3-1 · scorers: none
- GW5 H Aston Villa 2–3 · xG 1.56–1.16 · poss 64% · 4-2-3-1 · scorers: Conor Gallagher 86', Jan Paul van Hecke 90'
- GW6 A Manchester United 1–1 · xG 1.62–0.80 · poss 50% · 4-2-3-1 · scorers: Dominic Solanke 90'
- GW7 H Coventry City 3–1 · xG 0.86–0.77 · poss 65% · 3-1-4-2 · scorers: James Maddison 14', Omar Marmoush 58', Ben Davies 90'
- GW8 A Chelsea 2–0 · xG 0.74–0.47 · poss 69% · 4-2-3-1 · scorers: Mike Penders 77', Mathys Tel 87'
- GW9 H Crystal Palace 2–0 · xG 3.47–0.14 · poss 79% · 4-2-3-1 · scorers: Archie Gray 25', Jan Paul van Hecke 73'
- GW10 A Leeds United 0–1 · xG 0.72–1.96 · poss 62% · 4-3-3 · scorers: none
- GW11 H Ipswich Town 2–0 · xG 2.65–0.47 · poss 62% · 4-2-3-1 · scorers: Luca Williams-Barnett 15', Dominic Solanke 51'
- GW12 A Sunderland 2–0 · xG 1.40–0.71 · poss 76% · 4-2-3-1 · scorers: James Maddison 35', James Maddison 70'
### Corner takers observed (LiveScore Block L)
- Mateus Fernandes: 11 corners (11 left, 0 right, 3 short)
- Savio: 10 corners (1 left, 9 right, 3 short)
- Mathys Tel: 7 corners (7 left, 0 right, 3 short)
- Mohammed Kudus: 7 corners (0 left, 7 right, 3 short)
- Sandro Tonali: 5 corners (3 left, 2 right, 1 short)
- Omar Marmoush: 5 corners (5 left, 0 right, 1 short)
- Andrew Robertson: 4 corners (0 left, 4 right, 1 short)
- Pedro Porro: 3 corners (0 left, 3 right, 1 short)
- James Maddison: 3 corners (3 left, 0 right, 2 short)
- Dejan Kulusevski: 1 corners (0 left, 1 right)
