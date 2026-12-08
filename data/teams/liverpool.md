# Liverpool FC — data doc
*Feeder-written (2026-12-08 07:42 UTC); do not edit. Narrative: `profiles/teams/liverpool.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-08 07:42 UTC)
**Manager:** Andoni Iraola · **Venue:** Anfield · **SofaScore:** https://www.sofascore.com/football/team/liverpool/44 · **FPL code:** LIV
**Table:** 3rd, 25 pts (7W 4D 3L, GF 21 GA 15) · Home 12th (3-2-2, 10:7) · Away 2nd (4-2-1, 11:8)
**Standing context (F15):** 24 league games left · points v 4th +1, v 5th +2, v 17th (last safe) +13, v 18th +13 · goal difference +6
**Suspension watch (D7, all players of the club):** Virgil — 🟨 2 from a ban (3/5); Kerkez — 🟨 2 from a ban (3/5); Mac Allister — ⛔ SUSPENDED (Suspended until 19 Dec); Munoz — 🟨 2 from a ban (3/5); Araujo — 🟨 **ONE FROM A BAN** (4/5 before GW19); Barcola — ⛔ SUSPENDED (Suspended until 19 Dec) [FPL]
**Goal timing & game state (F17, 14 league matches):** goals after 75′ — for 5/21 (24%), against 4/15 (27%) · scored first 7, conceded first 6 (43% of matches), goalless 1 · points from losing positions 5 of 18 (6 matches behind at some point) · points from winning positions 22 of 24 (8 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Virgil (DEF) 9.2/90, hit 7/14; Jacquet (DEF) 9.1/90, hit 7/14; Araujo (DEF) 9.0/90, hit 5/14; Mac Allister (MID) 11.4/90, hit 2/14; Szoboszlai (MID) 8.6/90, hit 1/12; Gakpo (MID) 7.0/90, hit 1/8
**Manager tenure (F13, SofaScore):** Andoni Iraola since 01 Jul 2026 · 21 matches in charge, all competitions (13W 4D 4L) · 14 league matches this season · contract to 30 Jun 2028 · previous club Bournemouth · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Everton — last 4: Nov 2026 Premier League Everton 1–1 Liverpool FC (yellows 2–1, xG 0.71–1.59); Apr 2026 Premier League Everton 1–2 Liverpool FC (yellows 2–0, xG 1.00–1.45); Sep 2025 Premier League Liverpool FC 2–1 Everton (yellows 2–3, xG 0.90–0.70); Apr 2025 Premier League Liverpool FC 1–0 Everton (yellows 2–2, xG 1.47–0.67) · 14 yellows in 4 | v Manchester United — last 4: Nov 2026 Premier League Liverpool FC 4–0 Manchester United (yellows 1–0, reds 0–1, xG 4.35–0.65); May 2026 Premier League Manchester United 3–2 Liverpool FC (yellows 2–2, xG 2.34–0.88); Oct 2025 Premier League Liverpool FC 1–2 Manchester United (yellows 0–2, xG 2.74–1.34); Jan 2025 Premier League Liverpool FC 2–2 Manchester United (yellows 2–4, xG 2.82–1.05) · 13 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 57.3%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 2.2/match (line height), fast breaks 1.9/match (season), both sides' xG 3.56/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 13 (permanent 9, loan 1, free 0, loan returns 3) · out 12 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 14 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 25.09 | 4 | Big chances against | 29 | 5 |
| xGOT | 20.30 | 6 | Box shots against | 116 | 8 |
| xA | 16.30 | 3 | Corners against | 60 | 5 |
| Shots | 245 | 2 | Crosses faced | 213 | 3 |
| SoT | 70 | 6 | Dribbled past | 83 | 2 |
| Big chances | 33 | 12 | Errors→shot | 10 | 10 |
| Shots in box | 153 | 2 | GK goals prevented | 0.47 | 8 |
| Corners | 89 | 2 | Clearances | 368 | 12 |
| Crosses | 296 | 3 | Tackles | 216 | 13 |
| Fast breaks | 27 | 1 | Interceptions | 137 | 4 |
| FK shots | 13 | 1 | Def. contributions | 776 | 12 |
| Possession % | 55 | 5 | Aerial % | 57.54 | 1 |
| Pass % | 83.79 | 8 | Duel % | 51.34 | 6 |
| Long balls | 551 | 4 | Fouls | 188 | 17 |
| Dribbles | 133 | 2 | Yellows | 33 | 16 |
| Shots against | 186 | 10 | Km covered | 1550 | 20 |
| SoT against | 54 | 8 | Sprints | 1825 | 1 |
Per match: xG 1.79 · xGOT 1.45 · shots 17.5 · shots against 13.3 · big chances 2.4 for / 2.1 against · corners 6.4 / 4.3 · crosses 21.1 / 15.2 · possession 55.0%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9 | H | Arsenal | 0–1 | 1.05/— | 0.98/— | 56 | 17/10 | 0/3 | 14/6 | 9/3 | 1/2 | 7/4 | 33/5 v 10/4 | 3/2 |
| 10 | A | Crystal Palace | 3–1 | 2.65/— | 2.60/— | 46 | 20/19 | 8/7 | 18/12 | 4/5 | 5/5 | 7/4 | 21/8 v 22/6 | 3/0 |
| 11 | H | Manchester United | 4–0 | 4.35/— | 0.65/— | 63 | 28/10 | 11/3 | 19/4 | 10/2 | 9/0 | 15/5 | 23/3 v 12/3 | 2/2 |
| 12 | A | Everton | 1–1 | 1.59/— | 0.71/— | 64 | 21/14 | 3/4 | 11/7 | 7/5 | 1/1 | 9/5 | 30/7 v 17/2 | 2/2 |
| 13 | H | Sunderland | 2–1 | 2.68/— | 0.72/— | 69 | 27/10 | 7/2 | 15/8 | 9/3 | 5/1 | 10/2 | 41/8 v 12/5 | 2/1 |
| 14 | A | Chelsea | 0–3 | 0.65/— | 2.76/— | 46 | 9/23 | 2/10 | 5/17 | 4/6 | 1/4 | 3/7 | 9/5 v 15/2 | 1/2 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9 | H | Arsenal | 0–1 | 4-2-3-1 | 18/10 | 4/4 | 0/0 | 464/372 | 72/45 | Bradley (Knee Injury), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Frimpong (Hamstring Injury) | Dowman (ban (red)), Saka (Muscle Injury), Saliba (Back Injury) | Andy Madley |
| 10 | A | Crystal Palace | 3–1 | 4-2-3-1 | 18/10 | 4/2 | 0/0 | 358/420 | 60/60 | Bradley (Knee Injury), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Frimpong (Hamstring Injury), Gravenberch (Heel Injury; doubtful) | Mateta (ban (red)), Riad (Knee Injury), Sarr (Groin Injury), Tomiyasu (Calf Injury) | Tony Harrington |
| 11 | H | Manchester United | 4–0 | 4-2-3-1 | 15/7 | 1/0 | 0/1 | 581/341 | 70/31 | Gakpo (injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury; doubtful) | Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury) | Samuel Barrott |
| 12 | A | Everton | 1–1 | 4-2-3-1 | 8/13 | 1/2 | 0/0 | 581/326 | 71/34 | Gakpo (Muscle Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury; doubtful) | Tarkowski (ban (red)) | Michael Oliver |
| 13 | H | Sunderland | 2–1 | 4-2-3-1 | 6/8 | 1/1 | 0/0 | 562/257 | 60/60 | Gakpo (Muscle Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury) | Meunier (ban (red)), Brobbey (Physical Discomfort), Ballard (Hamstring Injury), Fée (Physical Discomfort), Xhaka (Muscle Injury), Diarra (Muscle Injury), Mundle (Knee Injury), Alderete (Illness; doubtful) | Lewis Smith |
| 14 | A | Chelsea | 0–3 | 4-2-3-1 | 13/13 | 5/4 | 1/0 | 426/494 | 36/50 | Gakpo (Muscle Injury), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Frimpong (Illness), Gravenberch (Heel Injury) | Anselmino (Knock Injury), Hato (Knock Injury), Pedro (Muscle Injury), Lacroix (Hamstring Injury), James (Knee Injury) | Simon Hooper |
Per match: fouls 13.4 / 10.1 · yellows 2.50 / 2.21 · reds 2 / 3 (season) · offsides forced 2.2, committed 1.9 · crosses attempted 21.1 / faced 15.2. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (7): xG 1.89 for / 1.14 against per match · Away (7): xG 1.69 / 1.44. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW14 A v Chelsea 0–3 (Sat 05 Dec 12:30 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Alisson | G | 90 | 7.6 | 0.00 | 0.00 | 0 | 0 | 3 | 0 | 50 |
| Ronald Araújo | D | 83 | 6.9 | 0.00 | 0.06 | 1 | 0 | 15 | 1 | 61 |
| Jérémy Jacquet | D | 90 | 6.5 | 0.00 | 0.01 | 0 | 0 | 7 | 0 | 56 |
| Virgil van Dijk | D | 90 | 6.8 | 0.00 | 0.01 | 1 | 0 | 6 | 0 | 70 |
| Miloš Kerkez | D | 90 | 6.2 | 0.00 | 0.05 | 0 | 0 | 4 | 3 | 72 |
| Alexis Mac Allister | M | 64 | 6.8 | 0.00 | 0.01 | 0 | 0 | 8 | 0 | 47 |
| Dominik Szoboszlai | M | 89 | 6.6 | 0.30 | 0.04 | 0 | 4 | 4 | 3 | 58 |
| Víctor Muñoz | M | 90 | 6.7 | 0.10 | 0.07 | 1 | 1 | 2 | 2 | 50 |
| Florian Wirtz | M | 83 | 7.3 | 0.10 | 0.04 | 0 | 1 | 7 | 0 | 54 |
| Bradley Barcola | M | 60 | 5.6 | 0.03 | 0.01 | 0 | 1 | 1 | 0 | 30 |
| Alexander Isak | F | 64 | 7.5 | 0.02 | 0.10 | 2 | 1 | 0 | 0 | 15 |
Subs used: Trey Nyoni (26'), Lewis Koumas (26'), Joe Gomez (13'), Rio Ngumoha (13'), James McConnell (1')
Goals: 17' Moisés Caicedo (assist Pedro Neto) [opp]; 82' Emmanuel Emegha [opp]; 87' Estêvão (assist Moisés Caicedo) [opp]
Substitutions (own): 64' Lewis Koumas for Alexander Isak; 64' Trey Nyoni for Alexis Mac Allister; 83' Rio Ngumoha for Florian Wirtz; 83' Joe Gomez for Ronald Araújo; 90' James McConnell for Dominik Szoboszlai
Cards: 13' Ronald Araújo (yellow, own); 27' Levi Colwill (yellow, opp); 32' Cole Palmer (yellow, opp); 33' Alexis Mac Allister (yellow, own); 51' Bradley Barcola (yellow, own); 60' Bradley Barcola (yellowRed, own); 85' Emmanuel Emegha (yellow, opp); 85' Emiliano Martínez (yellow, opp); 86' Víctor Muñoz (yellow, own)
**Baseline XI change vs GW13 (4-2-3-1 → 4-2-3-1):** in — Alexis Mac Allister, Bradley Barcola, Miloš Kerkez; out — Kostas Tsimikas, Rio Ngumoha, Trey Nyoni.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 9 | H Arsenal | 16' | AGAINST | Kai Havertz | Declan Rice | [no Understat] | — |
| 10 | A Crystal Palace | 40' | FOR | Alexis Mac Allister | Dominik Szoboszlai | [no Understat] | — |
| 10 | A Crystal Palace | 54' | FOR | Florian Wirtz | Bradley Barcola | [no Understat] | — |
| 10 | A Crystal Palace | 89' | FOR | Alexander Isak | Florian Wirtz | [no Understat] | — |
| 10 | A Crystal Palace | 90' | AGAINST | Eddie Nketiah | — | penalty | — |
| 11 | H Manchester United | 10' | FOR | Dominik Szoboszlai | — | [no Understat] | — |
| 11 | H Manchester United | 13' | FOR | Florian Wirtz | Rio Ngumoha | [no Understat] | — |
| 11 | H Manchester United | 66' | FOR | Rio Ngumoha | Bradley Barcola | [no Understat] | — |
| 11 | H Manchester United | 82' | FOR | Víctor Muñoz | Florian Wirtz | [no Understat] | — |
| 12 | A Everton | 5' | FOR | Dominik Szoboszlai | Florian Wirtz | [no Understat] | — |
| 12 | A Everton | 25' | AGAINST | Jeremie Frimpong | — | own goal | — |
| 13 | H Sunderland | 9' | FOR | Florian Wirtz | Víctor Muñoz | [no Understat] | — |
| 13 | H Sunderland | 33' | AGAINST | Wilson Isidor | Trai Hume | [no Understat] | — |
| 13 | H Sunderland | 90' | FOR | Bradley Barcola | — | [no Understat] | — |
| 14 | A Chelsea | 17' | AGAINST | Moisés Caicedo | Pedro Neto | [no Understat] | — |
| 14 | A Chelsea | 82' | AGAINST | Emmanuel Emegha | — | [no Understat] | — |
| 14 | A Chelsea | 87' | AGAINST | Estêvão | Moisés Caicedo | [no Understat] | — |
Scored 21: [no Understat] 10, open play 9, penalty 1, own goal 1 · Conceded 15: open play 7, [no Understat] 5, penalty 2, own goal 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW12 FOR v Everton 5' Dominik Szoboszlai (assist Florian Wirtz): — no commentary line — · before: 4' Attempt missed. Thierno Barry (Everton) header from the centre of the box misses to the righ ‹ 3' Attempt saved. James Garner (Everton) right footed shot from outside the box is saved in the ‹ 3' Corner, Everton. Conceded by Alisson Becker.
- GW12 FOR v Everton 25' Jeremie Frimpong [OG]: — no commentary line —
- GW13 FOR v Sunderland 9' Florian Wirtz (assist Víctor Muñoz.Goal confirmed): — no commentary line — · before: 8' Attempt missed. Víctor Muñoz (Liverpool) left footed shot from the right side of the box mis ‹ 6' Foul by Chris Rigg (Sunderland). ‹ 6' Rio Ngumoha (Liverpool) wins a free kick on the left wing.
- GW13 AG v Sunderland 33' Wilson Isidor (assist Trai Hume): — no commentary line — · before: 32' Attempt blocked. Wilson Isidor (Sunderland) left footed shot from the centre of the box is  ‹ 32' Attempt blocked. Chemsdine Talbi (Sunderland) right footed shot from outside the box is blo ‹ 31' Foul by Wilson Isidor (Sunderland).
- GW13 FOR v Sunderland 90+5' Bradley Barcola: — no commentary line — · before: 90+3' Attempt blocked. Bradley Barcola (Liverpool) right footed shot from the left side of the  ‹ 90+1' Corner, Liverpool. Conceded by Trai Hume. ‹ 90' Delay over. They are ready to continue.
- GW14 AG v Chelsea 17' Moisés Caicedo (assist Pedro Neto): — no commentary line — · before: 16' Corner, Chelsea. Conceded by Bradley Barcola. ‹ 14' Delay over. They are ready to continue. ‹ 13' Delay in match because of an injury Jérémy Jacquet (Liverpool).
- GW14 AG v Chelsea 82' Emanuel Emegha: — no commentary line — · before: 81' Attempt missed. Josh Acheampong (Chelsea) right footed shot from outside the box is close,  ‹ 81' Attempt saved. Cole Palmer (Chelsea) left footed shot from the centre of the box is saved i ‹ 78' Attempt saved. Emmanuel Emegha (Chelsea) right footed shot from the centre of the box is sa
- GW14 AG v Chelsea 87' Estêvão (assist Moisés Caicedo): — no commentary line — · before: 86' Víctor Muñoz (Liverpool) has gone down, but the referee deems it simulation. ‹ 86' Víctor Muñoz (Liverpool) is shown the yellow card. ‹ 85' Emiliano Martínez (Chelsea) is shown the yellow card.

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW9 H v Arsenal 16' Kai Havertz: Alisson error leading to the goal [CONFIRMED — SofaScore error flag]; Jérémy Jacquet error leading to the goal [CONFIRMED — SofaScore error flag]
  · GW9 other flags: Bradley Barcola errorLeadToAShot 1
- GW10 A v Crystal Palace 90' Eddie Nketiah [pen]: Miloš Kerkez conceded the penalty [CONFIRMED — SofaScore]
  · GW10 other flags: Virgil van Dijk lastManTackle 1; Jérémy Jacquet errorLeadToAShot 1
- GW12 A v Everton 25' Jeremie Frimpong [OG]: Jeremie Frimpong own goal [CONFIRMED — SofaScore]
  · GW12 other flags: Alisson errorLeadToAShot 1; Miloš Kerkez lastManTackle 1
- GW13 H v Sunderland 33' Wilson Isidor: no structured culprit — reports only
- GW14 A v Chelsea 17' Moisés Caicedo: no structured culprit — reports only
- GW14 A v Chelsea 82' Emmanuel Emegha: no structured culprit — reports only
- GW14 A v Chelsea 87' Estêvão: no structured culprit — reports only
  · GW14 other flags: Miloš Kerkez errorLeadToAShot 1; Jérémy Jacquet errorLeadToAShot 1

### xG by situation (E5, Understat, 8 matches: GW1, 2, 3, 4, 5, 6, 7, 8)
| Situation | Shots for | xG for | Goals for | Shots against | xG against | Goals against |
|---|---|---|---|---|---|---|
| open play | 88 | 7.74 | 9 | 84 | 9.24 | 7 |
| corner | 21 | 2.72 | 0 | 9 | 0.42 | 0 |
| set piece | 5 | 0.27 | 0 | 3 | 0.14 | 0 |
| direct FK | 8 | 0.42 | 0 | 4 | 0.20 | 0 |
| penalty | 1 | 0.76 | 1 | 1 | 0.76 | 1 |
Totals per match: xG 1.49 (npxG 1.39) for, xGA 1.34 (np 1.25) against · dead-ball share of xG 35% for, 14% against · penalties won 1, conceded 1 (E9; includes missed).

**Corner shot zones (E6, Understat; lane from the attacking team's view, side of delivery not published):** for — 21 shots, xG 2.72, 0 goals, headed 9: 6-yard box, central 4 shots, xG 1.89, 0 goals; penalty area, central 4 shots, xG 0.26, 0 goals; 6-yard box, right 3 shots, xG 0.24, 0 goals · against — 9 shots conceded, xG 0.42, 0 goals, headed 4: penalty area, central 2 shots, xG 0.17, 0 goals; penalty area, right 2 shots, xG 0.09, 0 goals; 6-yard box, central 1 shots, xG 0.08, 0 goals. Delivery type (in/out-swinging) and first-contact winner are video items — see the narrative Set pieces block.

**Set-piece defending (F10, 8 league matches):** corners faced 33 · corner shots conceded 9 (headed 4), xG 0.42, goals 0 · xG per corner faced 0.013 (rank 20 of 20, 1 = weakest) · weak zone: none stands out · signal: **STRONG — no corner pairing against them** [DERIVED] · scheme: not recorded  (claude/set-piece-takers.md)

**Corners (E10 data layer):** observed takers GW1–14 [CONFIRMED — LiveScore Block L, 90 corners; side L/R as LiveScore records it; foot from SofaScore]: Dominik Szoboszlai 39 (19L/20R, 3 short, right foot); Konstantinos Tsimikas 20 (7L/13R, 3 short, left foot); Alexis Mac Allister 12 (5L/7R, 5 short, right foot); Florian Wirtz 10 (7L/3R, 2 short, right foot). First contact on corners that ended in a shot (Understat) — for: Alexander Isak 4 (4 headed), Alexis Mac Allister 4 (3 headed), Cody Gakpo 2 (1 headed), Víctor Muñoz 2 (1 headed), Florian Wirtz 2 · against (who beat them): Joshua King 2, Elliot Anderson 2, Murillo 1 (1 headed), Calvin Bassey 1 (1 headed), Ryan Christie 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 43.4 (rank 4 of 20, 1 = highest line) · block length 23.0 (rank 18, 1 = most compact) · width 67.7. Per match: GW9 H v Arsenal 4-2-3-1: back line 46, front 68, length 23, width 62 (56% poss); GW10 A v Crystal Palace 4-2-3-1: back line 42, front 63, length 21, width 65 (46% poss); GW11 H v Manchester United 4-2-3-1: back line 50, front 72, length 23, width 69 (63% poss); GW12 A v Everton 4-2-3-1: back line 45, front 63, length 18, width 67 (64% poss); GW13 H v Sunderland 4-2-3-1: back line 46, front 69, length 23, width 68 (69% poss); GW14 A v Chelsea 4-2-3-1: back line 36, front 58, length 22, width 65 (46% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 1.71/match and 2.3 pts/match v 1.82 and 1.6 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW2 H v Nottingham Forest 2–2, xG 1.75, box shots 8, poss 69%; GW3 A v Ipswich Town 2–0, xG 0.69, box shots 5, poss 55%; GW13 H v Sunderland 2–1, xG 2.68, box shots 15, poss 69%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Wirtz 6, Szoboszlai 5, Ngumoha 1** · FPL editorial order: Szoboszlai #1, Mac Allister #2, Wirtz #3
- Direct free-kick shooters: **Szoboszlai 6, Allister 2** · FPL order: Szoboszlai #1, Wirtz #2, Mac Allister #3
- Penalties taken: **Szoboszlai 1** · FPL order: Szoboszlai #1, Isak #2, Gakpo #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Szoboszlai 2, Jacquet 1, Wirtz 1**
- Corner targets (headed shots from corners): **Isak 4, Allister 3, Muñoz 1, Gakpo 1** · corner shots 21
- **DISAGREEMENT:** observed corner taker Florian Wirtz (6) v FPL #1 Szoboszlai — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Florian Wirtz 8 (0.63/90, percentile 95, 1147 min); Cody Gakpo 4 (0.60/90, percentile 94, 604 min); Alexis Mac Allister 5 (0.45/90, percentile 87, 1011 min) · club total 24 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 359 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 7, field tilt 70.5, possession 60%, box entries 9, direct speed 2.2, SCA 50; GW2: PPDA 4.89, field tilt 72.8, possession 68.3%, box entries 12, direct speed 1.97, SCA 26; GW3: PPDA 10.88, field tilt 58, possession 54.1%, box entries 8, direct speed 1.83, SCA 19; GW4: PPDA 9.48, field tilt 63.3, possession 55.5%, box entries 9, direct speed 2.72, SCA 26; GW5: PPDA 9.83, field tilt 44.8, possession 53.4%, box entries 10, direct speed 2.71, SCA 24; GW6: PPDA 9.5, field tilt 35.3, possession 35.4%, box entries 6, direct speed 3.1, SCA 21; GW7: PPDA 7.29, field tilt 68.8, possession 60.1%, box entries 21, direct speed 2.3, SCA 41; GW8: PPDA 16.41, field tilt 39.5, possession 36.5%, box entries 11, direct speed 3.59, SCA 19; GW9: PPDA 6.35, field tilt 61.1, possession 56.4%, box entries 29, direct speed 2.57, SCA 34; GW10: PPDA 10.93, field tilt 46.6, possession 46.4%, box entries 14, direct speed 3.07, SCA 36; GW11: PPDA 6.95, field tilt 85, possession 63.5%, box entries 36, direct speed 2.13, SCA 53; GW12: PPDA 7.96, field tilt 63, possession 63.6%, box entries 19, direct speed 2.02, SCA 42; GW13: PPDA 7.07, field tilt 76.4, possession 68.4%, box entries 21, direct speed 2.87, SCA 54; GW14: PPDA 8.68, field tilt 35.8, possession 46.1%, box entries 10, direct speed 2.32, SCA 17

**Zone 14 (C13, SofaScore heat-map points, 14 league matches):** for 42.4/match (rank 1 of 20) · conceded 23.1/match (rank 18 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 6.6/match · allowed 8.4/match · PPDA 9.2. Per match for/allowed: GW3 6/5; GW4 5/9; GW5 8/8; GW6 3/11; GW7 14/9; GW8 9/16 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Alisson (16, 3/3)
- DEF: Jérémy Jacquet (16, 3/3), Virgil van Dijk (16, 3/3), Ronald Araújo (13, 2/3), Miloš Kerkez (13, 2/3)
- MID: Florian Wirtz (16, 3/3), Dominik Szoboszlai (13, 3/3), Trey Nyoni (4, 1/3)
- FWD: Alexander Isak (15, 3/3)
- Contested slots: none · Excluded (FPL flag): Alexis Mac Allister — Suspended until 19 Dec; Bradley Barcola — Suspended until 19 Dec; Cody Gakpo — Calf injury - Expected back 12 Dec; Ryan Gravenberch — Foot injury - Unknown return date
- Absent last match (E12, SofaScore list): Gakpo (Muscle Injury), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Frimpong (Illness), Gravenberch (Heel Injury)
- Substitutions this season (C3): GW12 74' Jeremie Frimpong→Víctor Muñoz TACTICAL; GW12 59' Rio Ngumoha→Trey Nyoni TACTICAL; GW13 85' Ronald Araújo→Jeremie Frimpong LATE; GW13 78' Víctor Muñoz→Lewis Koumas TACTICAL; GW13 63' Rio Ngumoha→Bradley Barcola TACTICAL; GW13 63' Kostas Tsimikas→Miloš Kerkez TACTICAL; GW13 63' Trey Nyoni→Alexis Mac Allister CARD-RISK; GW14 90' Dominik Szoboszlai→James McConnell LATE; GW14 83' Florian Wirtz→Rio Ngumoha CHASING; GW14 83' Ronald Araújo→Joe Gomez CARD-RISK; GW14 64' Alexander Isak→Lewis Koumas CHASING; GW14 64' Alexis Mac Allister→Trey Nyoni CARD-RISK

### First-choice players and absences (F14) — generated 2026-12-08 07:42 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Alisson | start weight 16 | OK | a | — | — |
| CB | Jérémy Jacquet | start weight 16 | OK | a 100% | Ronald Araújo (DEF, not a CB by heat map) | — |
| CB | Virgil van Dijk | start weight 16 | OK | a 100% | Ronald Araújo (DEF, not a CB by heat map) | — |
| xGI #1 | Alexander Isak | xGI 8.13 | OK | a 100% | Dominik Szoboszlai | — |
| xGI #2 | Florian Wirtz | xGI 5.63 | OK | a 100% | Dominik Szoboszlai | — |
| Penalties #1 (FPL) | Szoboszlai | FPL order | OK | a 100% | Isak | — |
| Direct FK #1 (FPL) | Szoboszlai | FPL order | OK | a 100% | Wirtz | — |
| Corners (observed) | Dominik Szoboszlai | 39 corners taken | OK | a 100% | Konstantinos Tsimikas | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 A Newcastle United: all started · GW2 H Nottingham Forest: all started · GW3 A Ipswich Town: all started · GW4 H Fulham: all started · GW5 A Bournemouth: all started · GW6 H Manchester City: Alexander Isak (Thigh Injury) · GW7 A Brentford: all started · GW8 H Brighton & Hove Albion: all started · GW9 H Arsenal: all started · GW10 A Crystal Palace: all started · GW11 H Manchester United: all started · GW12 A Everton: all started · GW13 H Sunderland: all started · GW14 A Chelsea: all started

### Next fixtures (all competitions)
- Wed 09 Dec 20:00 UTC · UEFA Champions League R6 · H v FC Porto
- Sat 12 Dec 15:00 UTC · Premier League R15 · H v Leeds United
- Wed 16 Dec 20:00 UTC · EFL Cup R27 · H v Bournemouth
- Sat 19 Dec 17:30 UTC · Premier League R16 · H v Tottenham Hotspur
- Sat 26 Dec 17:30 UTC · Premier League R17 · A v Hull City
- Wed 30 Dec 20:15 UTC · Premier League R18 · A v Aston Villa

### FPL availability flags (players with league minutes this season)
Frimpong — Illness - 75% chance of playing (75%); Gakpo — Calf injury - Expected back 12 Dec (0%); Gravenberch — Foot injury - Unknown return date (0%); Mac Allister — Suspended until 19 Dec (0%); Barcola — Suspended until 19 Dec (0%)
<!-- AUTO:END -->
### Match-log facts (FX-09, one line per league match)
- GW1 A Newcastle United 2–2 · xG 2.98–1.58 · poss 61% · 4-2-3-1 · scorers: Cody Gakpo 55', Dominik Szoboszlai 90'
- GW2 H Nottingham Forest 2–2 · xG 1.75–2.30 · poss 69% · 4-2-3-1 · scorers: Alexander Isak 60', Víctor Muñoz 82'
- GW3 A Ipswich Town 2–0 · xG 0.69–0.75 · poss 55% · 4-2-3-1 · scorers: Alexander Isak 6', Alexander Isak 9'
- GW4 H Fulham 0–0 · xG 1.28–0.70 · poss 56% · 4-2-3-1 · scorers: none
- GW5 A Bournemouth 1–0 · xG 1.65–0.79 · poss 54% · 4-2-3-1 · scorers: Alexander Isak 57'
- GW6 H Manchester City 0–3 · xG 0.94–1.28 · poss 35% · 4-2-3-1 · scorers: none
- GW7 A Brentford 2–1 · xG 1.64–0.88 · poss 60% · 4-2-3-1 · scorers: Víctor Muñoz 62', Alexander Isak 70'
- GW8 H Brighton & Hove Albion 2–0 · xG 1.20–1.32 · poss 36% · 4-2-3-1 · scorers: Pascal Groß 17', Alexander Isak 21'
- GW9 H Arsenal 0–1 · xG 1.05–0.98 · poss 56% · 4-2-3-1 · scorers: none
- GW10 A Crystal Palace 3–1 · xG 2.65–2.60 · poss 46% · 4-2-3-1 · scorers: Alexis Mac Allister 40', Florian Wirtz 54', Alexander Isak 89'
- GW11 H Manchester United 4–0 · xG 4.35–0.65 · poss 63% · 4-2-3-1 · scorers: Dominik Szoboszlai 10', Florian Wirtz 13', Rio Ngumoha 66', Víctor Muñoz 82'
- GW12 A Everton 1–1 · xG 1.59–0.71 · poss 64% · 4-2-3-1 · scorers: Dominik Szoboszlai 5'
- GW13 H Sunderland 2–1 · xG 2.68–0.72 · poss 69% · 4-2-3-1 · scorers: Florian Wirtz 9', Bradley Barcola 90'
- GW14 A Chelsea 0–3 · xG 0.65–2.76 · poss 46% · 4-2-3-1 · scorers: none
### Corner takers observed (LiveScore Block L)
- Dominik Szoboszlai: 39 corners (19 left, 20 right, 3 short)
- Konstantinos Tsimikas: 20 corners (7 left, 13 right, 3 short)
- Alexis Mac Allister: 12 corners (5 left, 7 right, 5 short)
- Florian Wirtz: 10 corners (7 left, 3 right, 2 short)
- Cody Gakpo: 6 corners (4 left, 2 right, 1 short)
- Milos Kerkez: 2 corners (0 left, 2 right)
- Luke Chambers: 1 corners (0 left, 1 right)
