# Tottenham Hotspur — data doc
*Feeder-written (2026-12-22 07:41 UTC); do not edit. Narrative: `profiles/teams/tottenham.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-22 07:41 UTC)
**Manager:** Roberto De Zerbi · **Venue:** Tottenham Hotspur Stadium · **SofaScore:** https://www.sofascore.com/football/team/tottenham-hotspur/33 · **FPL code:** TOT
**Table:** 12th, 20 pts (5W 5D 6L, GF 17 GA 17) · Home 10th (3-3-2, 11:8) · Away 11th (2-2-4, 6:9)
**Standing context (F15):** 22 league games left · points v 4th -9, v 5th -7, v 17th (last safe) +7, v 18th +8 · goal difference +0
**Suspension watch (D7, all players of the club):** Van Hecke — 🟨 2 from a ban (3/5); Van de Ven — 🟨 **ONE FROM A BAN** (4/5 before GW19); Gallagher — 🟨 2 from a ban (3/5); Fernandes — 🟨 **ONE FROM A BAN** (4/5 before GW19) [FPL]
**Goal timing & game state (F17, 16 league matches):** goals after 75′ — for 6/17 (35%), against 3/17 (18%) · scored first 6, conceded first 8 (50% of matches), goalless 2 · points from losing positions 2 of 24 (8 matches behind at some point) · points from winning positions 16 of 18 (6 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Van Hecke (DEF) 8.2/90, hit 5/15; Fernandes (MID) 11.7/90, hit 4/14; Tonali (MID) 8.8/90, hit 4/14; Bentancur (MID) 13.8/90, hit 3/10; Gray (MID) 8.7/90, hit 3/14; Senesi (DEF) 11.1/90, hit 2/5
**Manager tenure (F13, SofaScore):** Roberto De Zerbi since 31 Mar 2026 · 25 matches in charge, all competitions (9W 7D 9L) · 16 league matches this season · contract to 30 Jun 2031 · previous club Olympique de Marseille · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Arsenal — last 4: Dec 2026 Premier League Tottenham Hotspur 1–1 Arsenal (yellows 2–1, xG 1.51–0.92); Feb 2026 Premier League Tottenham Hotspur 1–4 Arsenal (yellows 2–1, xG 0.70–2.07); Nov 2025 Premier League Arsenal 4–1 Tottenham Hotspur (yellows 1–3, xG 1.93–0.07); Jan 2025 Premier League Arsenal 2–1 Tottenham Hotspur (yellows 3–1, xG 1.45–0.78) · 14 yellows in 4 | v Chelsea — last 4: Oct 2026 Premier League Chelsea 0–2 Tottenham Hotspur (yellows 4–3, reds 1–0, xG 0.47–0.74); May 2026 Premier League Chelsea 2–1 Tottenham Hotspur (yellows 4–3, xG 0.63–1.27); Nov 2025 Premier League Tottenham Hotspur 0–1 Chelsea (yellows 4–2, xG 0.12–3.68); Apr 2025 Premier League Chelsea 1–0 Tottenham Hotspur (yellows 5–5, xG 1.10–0.87) · 30 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 61.2%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 2.5/match (line height), fast breaks 0.5/match (season), both sides' xG 2.50/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 19 (permanent 10, loan 2, free 0, loan returns 7) · out 19 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 16 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 21.41 | 14 | Big chances against | 29 | 2 |
| xGOT | 21.75 | 11 | Box shots against | 130 | 7 |
| xA | 16.43 | 8 | Corners against | 64 | 2 |
| Shots | 246 | 7 | Crosses faced | 235 | 3 |
| SoT | 74 | 8 | Dribbled past | 111 | 7 |
| Big chances | 37 | 14 | Errors→shot | 17 | 16 |
| Shots in box | 156 | 7 | GK goals prevented | -0.75 | 12 |
| Corners | 113 | 1 | Clearances | 325 | 17 |
| Crosses | 354 | 2 | Tackles | 270 | 7 |
| Fast breaks | 8 | 20 | Interceptions | 112 | 20 |
| FK shots | 10 | 3 | Def. contributions | 761 | 18 |
| Possession % | 62.19 | 2 | Aerial % | 54.84 | 2 |
| Pass % | 88.26 | 1 | Duel % | 50.41 | 9 |
| Long balls | 376 | 20 | Fouls | 218 | 18 |
| Dribbles | 153 | 2 | Yellows | 31 | 6 |
| Shots against | 194 | 5 | Km covered | 1834 | 13 |
| SoT against | 59 | 5 | Sprints | 1764 | 11 |
Per match: xG 1.34 · xGOT 1.36 · shots 15.4 · shots against 12.1 · big chances 2.3 for / 1.8 against · corners 7.1 / 4.0 · crosses 22.1 / 14.7 · possession 62.2%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11 | H | Ipswich Town | 2–0 | 2.65/— | 0.47/— | 62 | 17/11 | 8/3 | 15/5 | 3/8 | 3/0 | 8/6 | 19/6 v 14/3 | 2/1 |
| 12 | A | Sunderland | 2–0 | 1.40/— | 0.71/— | 76 | 10/7 | 4/1 | 5/5 | 0/3 | 2/1 | 5/1 | 15/4 v 13/2 | 0/3 |
| 13 | H | Fulham | 1–1 | 0.49/— | 0.85/— | 57 | 12/9 | 1/4 | 7/6 | 8/0 | 0/3 | 5/1 | 17/2 v 11/2 | 5/3 |
| 14 | H | Arsenal | 1–1 | 1.51/— | 0.92/— | 40 | 13/10 | 4/4 | 8/7 | 4/2 | 3/2 | 3/3 | 11/3 v 17/5 | 4/2 |
| 15 | A | Hull City | 0–2 | 1.63/— | 1.37/— | 79 | 21/11 | 6/5 | 13/6 | 7/1 | 3/1 | 12/5 | 36/6 v 13/3 | 2/0 |
| 16 | A | Liverpool FC | 1–2 | 1.34/— | 1.65/— | 53 | 18/21 | 7/7 | 11/14 | 5/6 | 3/4 | 5/7 | 19/5 v 16/3 | 2/1 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11 | H | Ipswich Town | 2–0 | 4-2-3-1 | 17/17 | 4/1 | 0/0 | 591/354 | 68/39 | Tel (Hamstring Injury), Mudryk (Ankle Injury), Adarabioyo (Knock Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury) | — | Robert Jones |
| 12 | A | Sunderland | 2–0 | 4-2-3-1 | 13/10 | 2/2 | 0/1 | 725/216 | 98/49 | Tel (Hamstring Injury), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury), Bergvall (Illness; doubtful), Adarabioyo (Knock Injury; doubtful) | Danso (club decision), Brobbey (Physical Discomfort), Ballard (Hamstring Injury), Xhaka (Muscle Injury), Diarra (Muscle Injury), Mundle (Knee Injury), Alderete (Illness; doubtful) | Peter Bankes |
| 13 | H | Fulham | 1–1 | 4-3-3 | 15/8 | 1/2 | 0/0 | 562/430 | 67/39 | Tel (Hamstring Injury), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury), Maddison (Lack of Fitness; doubtful) | Lecomte (Achilles Tendon Injury), Rowe (Hip Injury), Andersen (Knock Injury), Bobb (Groin Injury) | Paul Tierney |
| 14 | H | Arsenal | 1–1 | 4-2-3-1 | 16/12 | 2/1 | 0/0 | 348/535 | 54/49 | Tel (Hamstring Injury), Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury) | Zubimendi (Hamstring Injury) | Michael Oliver |
| 15 | A | Hull City | 0–2 | 4-2-3-1 | 9/14 | 3/4 | 0/0 | 692/173 | 78/44 | Mudryk (Ankle Injury), Sávio (Muscle Injury), Odobert (Cruciate Ligament Injury), Simons (Cruciate Ligament Injury) | Matazo (Cruciate Ligament Injury), Stroud (Abdominal Injury), Morita (Muscle Injury), Targett (Ankle Injury), Iroegbunam (Hamstring Injury) | Tony Harrington |
| 16 | A | Liverpool FC | 1–2 | 4-2-3-1 | 13/13 | 3/4 | 0/0 | 489/440 | 52/58 | Williams-Barnett (Muscle Cramps), Mudryk (Ankle Injury), Adarabioyo (injury) | Gravenberch (Heel Injury), Endo (Muscle Injury), Dijk (Knee Injury; doubtful) | Chris Kavanagh |
Per match: fouls 13.6 / 12.8 · yellows 1.94 / 2.31 · reds 1 / 3 (season) · offsides forced 2.0, committed 2.1 · crosses attempted 22.1 / faced 14.7. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (8): xG 1.54 for / 0.77 against per match · Away (8): xG 1.14 / 1.47. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW16 A v Liverpool FC 1–2 (Sat 19 Dec 17:30 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Antonín Kinský | G | 90 | 7.4 | 0.00 | 0.00 | 0 | 0 | 3 | 0 | 56 |
| Pedro Porro | D | 89 | 6.7 | 0.06 | 0.08 | 1 | 1 | 7 | 4 | 57 |
| Jan Paul van Hecke | D | 90 | 8 | 0.16 | 0.08 | 1 | 2 | 12 | 0 | 65 |
| Micky van de Ven | D | 90 | 7.3 | 0.00 | 0.02 | 1 | 0 | 11 | 0 | 94 |
| Andy Robertson | D | 71 | 6.4 | 0.00 | 0.03 | 1 | 0 | 6 | 3 | 48 |
| Sandro Tonali | M | 90 | 7.1 | 0.07 | 0.42 | 4 | 1 | 0 | 3 | 60 |
| Mateus Fernandes | M | 90 | 7.4 | 0.00 | 0.05 | 0 | 0 | 9 | 0 | 81 |
| Mohammed Kudus | M | 90 | 6.5 | 0.12 | 0.06 | 1 | 4 | 2 | 4 | 76 |
| James Maddison | M | 90 | 8.5 | 0.13 | 0.17 | 2 | 2 | 5 | 2 | 62 |
| Mathys Tel | M | 71 | 6.9 | 0.03 | 0.02 | 0 | 2 | 1 | 1 | 40 |
| Dominic Solanke | F | 89 | 6.3 | 0.65 | 0.00 | 1 | 3 | 2 | 0 | 28 |
Subs used: Destiny Udogie (19'), Omar Marmoush (19'), Lucas Bergvall (8'), Dejan Kulusevski (8')
Goals: 37' Cody Gakpo (assist Florian Wirtz) [opp]; 55' James Maddison (assist Mohammed Kudus) [own]; 83' Cody Gakpo (assist Bradley Barcola) [opp]
Substitutions (own): 71' Destiny Udogie for Andy Robertson; 71' Omar Marmoush for Mathys Tel; 89' Lucas Bergvall for Pedro Porro; 89' Dejan Kulusevski for Dominic Solanke
Cards: 35' Miloš Kerkez (yellow, opp); 48' Jérémy Jacquet (yellow, opp); 59' Mohammed Kudus (yellow, own); 61' Mateus Fernandes (yellow, own); 70' Mathys Tel (yellow, own); 76' Alisson (yellow, opp); 77' Ronald Araújo (yellow, opp)
**Baseline XI change vs GW15 (4-2-3-1 → 4-2-3-1):** in — Jan Paul van Hecke, Mateus Fernandes, Mathys Tel, Sandro Tonali; out — Archie Gray, Luca Williams-Barnett, Rodrigo Bentancur, Tosin Adarabioyo.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 11 | H Ipswich Town | 15' | FOR | Luca Williams-Barnett | Pedro Porro | [no Understat] | — |
| 11 | H Ipswich Town | 51' | FOR | Dominic Solanke | Luca Williams-Barnett | [no Understat] | — |
| 12 | A Sunderland | 35' | FOR | James Maddison | Andy Robertson | [no Understat] | — |
| 12 | A Sunderland | 70' | FOR | James Maddison | — | [no Understat] | — |
| 13 | H Fulham | 21' | AGAINST | Rodrigo Muniz | Antonee Robinson | [no Understat] | — |
| 13 | H Fulham | 60' | FOR | Lucas Bergvall | Omar Marmoush | [no Understat] | — |
| 14 | H Arsenal | 37' | FOR | Mohammed Kudus | Andy Robertson | [no Understat] | — |
| 14 | H Arsenal | 74' | AGAINST | Gabriel Magalhães | Declan Rice | [no Understat] | — |
| 15 | A Hull City | 10' | AGAINST | Antonín Kinský | — | own goal | — |
| 15 | A Hull City | 21' | AGAINST | Oliver McBurnie | — | penalty | — |
| 16 | A Liverpool FC | 37' | AGAINST | Cody Gakpo | Florian Wirtz | [no Understat] | — |
| 16 | A Liverpool FC | 55' | FOR | James Maddison | Mohammed Kudus | [no Understat] | — |
| 16 | A Liverpool FC | 83' | AGAINST | Cody Gakpo | Bradley Barcola | [no Understat] | — |
Scored 17: [no Understat] 9, open play 6, set piece 1, own goal 1 · Conceded 17: open play 8, [no Understat] 5, corner 2, own goal 1, penalty 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW14 FOR v Arsenal 37' Mohammed Kudus (assist Andy Robertson): — no commentary line — · before: 36' Attempt saved. Sandro Tonali (Tottenham Hotspur) left footed shot from the centre of the bo ‹ 36' Corner, Tottenham Hotspur. Conceded by David Raya. ‹ 35' Luca Williams-Barnett (Tottenham Hotspur) wins a free kick in the defensive half.
- GW14 AG v Arsenal 74' Gabriel Magalhães (assist Declan Rice): — no commentary line — · before: 73' Attempt saved. Viktor Gyökeres (Arsenal) right footed shot from the right side of the six y ‹ 71' Substitution, Tottenham Hotspur. Lucas Bergvall replaces James Maddison. ‹ 70' Attempt blocked. Jurriën Timber (Arsenal) header from the right side of the six yard box is
- GW15 FOR v Hull City 10' Antonin Kinsky [OG]: — no commentary line —
- GW15 AG v Hull City 21' Oli McBurnie [pen]: — no commentary line — · before: 21' Oliver McBurnie (Hull City) is shown the yellow card for excessive celebration. ‹ 19' Penalty conceded by Mohammed Kudus (Tottenham Hotspur) with a handball in the penalty area. ‹ 18' Attempt saved. Regan Slater (Hull City) left footed shot from the centre of the box is save
- GW16 AG v Liverpool FC 37' Cody Gakpo (assist Florian Wirtz): — no commentary line — · before: 36' Andy Robertson (Tottenham Hotspur) wins a free kick on the left wing. ‹ 36' Foul by Bradley Barcola (Liverpool). ‹ 35' Jan Paul van Hecke (Tottenham Hotspur) wins a free kick in the defensive half.
- GW16 FOR v Liverpool FC 55' James Maddison (assist Mohammed Kudus.Goal confirmed): — no commentary line — · before: 53' Attempt saved. Mathys Tel (Tottenham Hotspur) right footed shot from outside the box is sav ‹ 53' Corner, Tottenham Hotspur. Conceded by Alisson Becker. ‹ 51' Offside, Tottenham Hotspur. Dominic Solanke is caught offside.
- GW16 AG v Liverpool FC 83' Cody Gakpo (assist Bradley Barcola): — no commentary line — · before: 81' Jeremie Frimpong (Liverpool) hits the bar with a right footed shot from the right side of t ‹ 81' Foul by Bradley Barcola (Liverpool). ‹ 81' Destiny Udogie (Tottenham Hotspur) wins a free kick in the defensive half.

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW13 H v Fulham 21' Rodrigo Muniz: no structured culprit — reports only
  · GW13 other flags: Antonín Kinský errorLeadToAShot 1; Mateus Fernandes errorLeadToAShot 1
- GW14 H v Arsenal 74' Gabriel Magalhães: no structured culprit — reports only
- GW15 A v Hull City 10' Antonín Kinský [OG]: Antonín Kinský own goal [CONFIRMED — SofaScore]
- GW15 A v Hull City 21' Oliver McBurnie [pen]: Mohammed Kudus conceded the penalty [CONFIRMED — SofaScore]
  · GW15 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Antonín Kinský [CONFIRMED — SofaScore error flag]
  · GW15 other flags: James Maddison errorLeadToAShot 1; Pedro Porro errorLeadToAShot 1
- GW16 A v Liverpool FC 37' Cody Gakpo: no structured culprit — reports only
- GW16 A v Liverpool FC 83' Cody Gakpo: no structured culprit — reports only
  · GW16 other flags: Antonín Kinský errorLeadToAShot 1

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

**Corners (E10 data layer):** observed takers GW1–16 [CONFIRMED — LiveScore Block L, 56 corners; side L/R as LiveScore records it; foot from SofaScore]: Mateus Fernandes 11 (11L/0R, 3 short, right foot); Savio 10 (1L/9R, 3 short, left foot); Mathys Tel 7 (7L/0R, 3 short, right foot); Mohammed Kudus 7 (0L/7R, 3 short, left foot). First contact on corners that ended in a shot (Understat) — for: Sandro Tonali 4, Jan Paul van Hecke 3 (2 headed), Micky van de Ven 3 (2 headed), Mohammed Kudus 3, Dominic Solanke 2 (2 headed) · against (who beat them): Yoane Wissa 2 (1 headed) — 1 goal, Murillo 2, Nathan Collins 1 (1 headed), Dango Ouattara 1 (1 headed), Kristoffer Ajer 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 45.5 (rank 2 of 20, 1 = highest line) · block length 18.3 (rank 3, 1 = most compact) · width 64.7. Per match: GW11 H v Ipswich Town 4-2-3-1: back line 44, front 71, length 28, width 63 (62% poss); GW12 A v Sunderland 4-2-3-1: back line 51, front 60, length 9, width 74 (76% poss); GW13 H v Fulham 4-3-3: back line 50, front 70, length 21, width 66 (57% poss); GW14 H v Arsenal 4-2-3-1: back line 42, front 64, length 22, width 72 (40% poss); GW15 A v Hull City 4-2-3-1: back line 45, front 56, length 11, width 64 (79% poss); GW16 A v Liverpool FC 4-2-3-1: back line 42, front 60, length 18, width 63 (53% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 1.70/match and 2.3 pts/match v 1.26 and 1.0 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW3 A v Nottingham Forest 0–0, xG 1.06, box shots 8, poss 59%; GW11 H v Ipswich Town 2–0, xG 2.65, box shots 15, poss 62%; GW12 A v Sunderland 2–0, xG 1.40, box shots 5, poss 76%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Sávio 3, Robertson 2, Fernandes 2** · FPL editorial order: Pedro Porro #1, Sávio #2, Tel #3
- Direct free-kick shooters: **Tel 2, Marmoush 1, Maddison 1** · FPL order: Pedro Porro #1, Xavi #2, Tel #3
- Penalties taken: **—** · FPL order: Solanke #1, Marmoush #2, Kudus #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Robertson 2, Porro 1**
- Corner targets (headed shots from corners): **Hecke 2, Ven 2, Solanke 2, Tel 1** · corner shots 23
- **DISAGREEMENT:** observed corner taker Sávio (3) v FPL #1 Pedro Porro — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** James Maddison 5 (0.79/90, percentile 97, 571 min); Conor Gallagher 3 (0.57/90, percentile 93, 471 min); Luca Williams-Barnett 2 (0.52/90, percentile 91, 343 min); Sandro Tonali 7 (0.51/90, percentile 91, 1237 min); Andy Robertson 4 (0.35/90, percentile 84, 1017 min); Jan Paul van Hecke 4 (0.28/90, percentile 75, 1305 min) · club total 38 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 370 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 7.42, field tilt 55.1, possession 58.8%, box entries 13, direct speed 1.95, SCA 18; GW2: PPDA 9.4, field tilt 65.8, possession 57.5%, box entries 15, direct speed 2.14, SCA 33; GW3: PPDA 9.26, field tilt 58.4, possession 58.5%, box entries 10, direct speed 1.91, SCA 19; GW4: PPDA 8, field tilt 69.5, possession 62%, box entries 13, direct speed 1.5, SCA 28; GW5: PPDA 5.79, field tilt 75.2, possession 63.6%, box entries 17, direct speed 1.84, SCA 39; GW6: PPDA 7.75, field tilt 53.9, possession 50.4%, box entries 14, direct speed 2.16, SCA 21; GW7: PPDA 6.44, field tilt 68.1, possession 65.4%, box entries 15, direct speed 2.11, SCA 31; GW8: PPDA 6.91, field tilt 60.4, possession 68%, box entries 13, direct speed 2.32, SCA 29; GW9: PPDA 5.06, field tilt 95.4, possession 79.1%, box entries 33, direct speed 1.73, SCA 62; GW10: PPDA 8.12, field tilt 60, possession 60.6%, box entries 9, direct speed 2.46, SCA 14; GW11: PPDA 7.43, field tilt 59.3, possession 62.3%, box entries 18, direct speed 2.19, SCA 34; GW12: PPDA 7.3, field tilt 83.1, possession 75.5%, box entries 20, direct speed 1.83, SCA 18; GW13: PPDA 6.49, field tilt 53.5, possession 56.2%, box entries 9, direct speed 1.79, SCA 24; GW14: PPDA 13.93, field tilt 39.7, possession 39.6%, box entries 6, direct speed 2.09, SCA 24; GW15: PPDA 9.64, field tilt 82.4, possession 78.7%, box entries 22, direct speed 1.58, SCA 39

**Zone 14 (C13, SofaScore heat-map points, 16 league matches):** for 41.9/match (rank 2 of 20) · conceded 25.3/match (rank 15 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 7.0/match · allowed 8.1/match · PPDA 7.8. Per match for/allowed: GW3 3/6; GW4 7/8; GW5 12/4; GW6 9/8; GW7 5/11; GW8 6/7 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Antonín Kinský (16, 3/3)
- DEF: Micky van de Ven (15, 3/3), Jan Paul van Hecke (13, 2/3), Pedro Porro (12, 3/3), Tosin Adarabioyo (4, 1/3)
- MID: Mohammed Kudus (15, 3/3), Andy Robertson (14, 3/3), James Maddison (13, 3/3), Sandro Tonali (12, 2/3), Archie Gray (9, 1/3)
- FWD: Dominic Solanke (13, 3/3)
- Contested slots: M Archie Gray 9 v Luca Williams-Barnett 8 · Excluded (FPL flag): none
- Absent last match (E12, SofaScore list): Williams-Barnett (Muscle Cramps), Mudryk (Ankle Injury), Adarabioyo (injury)
- Substitutions this season (C3): GW14 89' Mohammed Kudus→Dejan Kulusevski LATE; GW14 89' Luca Williams-Barnett→Omar Marmoush INJURY [CONFIRMED: SofaScore flag + LiveScore 'injury']; GW14 71' James Maddison→Lucas Bergvall CARD-RISK; GW15 80' James Maddison→Omar Marmoush CHASING; GW15 80' Archie Gray→Dejan Kulusevski CHASING; GW15 72' Luca Williams-Barnett→Mathys Tel CHASING; GW15 71' Andy Robertson→Destiny Udogie CHASING; GW15 46' Tosin Adarabioyo→Marcos Senesi INJURY [CONFIRMED: SofaScore flag + LiveScore 'injury']; GW16 89' Pedro Porro→Lucas Bergvall LATE; GW16 89' Dominic Solanke→Dejan Kulusevski LATE; GW16 71' Andy Robertson→Destiny Udogie TACTICAL; GW16 71' Mathys Tel→Omar Marmoush CARD-RISK

### First-choice players and absences (F14) — generated 2026-12-22 07:41 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Antonín Kinský | start weight 16 | OK | a | — | — |
| CB | Micky van de Ven | start weight 15 | OK | a 100% | Marcos Senesi | — |
| CB | Jan Paul van Hecke | start weight 13 | OK | a 100% | Marcos Senesi | — |
| xGI #1 | Dominic Solanke | xGI 4.76 | OK | a | Mohammed Kudus | — |
| xGI #2 | Sandro Tonali | xGI 3.41 | OK | a 100% | Mohammed Kudus | — |
| Penalties #1 (FPL) | Solanke | FPL order | OK | a | Marmoush | — |
| Direct FK #1 (FPL) | Pedro Porro | FPL order | OK | a 100% | Tel | — |
| Corners (observed) | Mateus Fernandes | 11 corners taken | OK | a | Savio | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 A Brentford: Micky van de Ven (Physical Discomfort), Dominic Solanke (did not start) · GW2 H Newcastle United: Dominic Solanke (did not start) · GW3 A Nottingham Forest: Dominic Solanke (did not start) · GW4 H Everton: all started · GW5 H Aston Villa: all started · GW6 A Manchester United: Micky van de Ven (did not start) · GW7 H Coventry City: all started · GW8 A Chelsea: Dominic Solanke (did not start) · GW9 H Crystal Palace: all started · GW10 A Leeds United: Dominic Solanke (did not start) · GW11 H Ipswich Town: Micky van de Ven (did not start), Sandro Tonali (did not start) · GW12 A Sunderland: all started · GW13 H Fulham: Dominic Solanke (did not start) · GW14 H Arsenal: all started · GW15 A Hull City: Jan Paul van Hecke (did not start), Sandro Tonali (did not start) · GW16 A Liverpool FC: all started

### Next fixtures (all competitions)
- Sat 26 Dec 15:00 UTC · Premier League R17 · H v Bournemouth
- Tue 29 Dec 19:30 UTC · Premier League R18 · H v Brighton & Hove Albion
- Sun 03 Jan 16:30 UTC · Premier League R19 · A v Manchester City
- Wed 06 Jan 19:30 UTC · Premier League R20 · A v Fulham
- Sun 10 Jan 13:30 UTC · FA Cup R3 · A v Mansfield Town
- Sun 17 Jan 16:30 UTC · Premier League R21 · H v Leeds United

### FPL availability flags (players with league minutes this season)
Tosin — Calf injury - Unknown return date (0%); Sávio — Hamstring injury - Unknown return date (0%); Moore — Has joined FC Köln on loan for the rest of the season (0%); Richarlison — not included in squad. (0%); Mudryk — Ankle injury - Unknown return date (0%); Williams-Barnett — Fatigue - Expected back 26 Dec (0%)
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
- GW13 H Fulham 1–1 · xG 0.49–0.85 · poss 57% · 4-3-3 · scorers: Lucas Bergvall 60'
- GW14 H Arsenal 1–1 · xG 1.51–0.92 · poss 40% · 4-2-3-1 · scorers: Mohammed Kudus 37'
- GW15 A Hull City 0–2 · xG 1.63–1.37 · poss 79% · 4-2-3-1 · scorers: none
- GW16 A Liverpool FC 1–2 · xG 1.34–1.65 · poss 53% · 4-2-3-1 · scorers: James Maddison 55'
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
