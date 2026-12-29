# Liverpool FC — data doc
*Feeder-written (2026-12-29 07:35 UTC); do not edit. Narrative: `profiles/teams/liverpool.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-29 07:35 UTC)
**Manager:** Andoni Iraola · **Venue:** Anfield · **SofaScore:** https://www.sofascore.com/football/team/liverpool/44 · **FPL code:** LIV
**Table:** 4th, 30 pts (8W 6D 3L, GF 24 GA 17) · Home 8th (4-3-2, 12:8) · Away 4th (4-3-1, 12:9)
**Standing context (F15):** 21 league games left · points v 4th +0, v 5th +2, v 17th (last safe) +16, v 18th +17 · goal difference +7
**Suspension watch (D7, all players of the club):** Virgil — 🟨 2 from a ban (3/5); Kerkez — ⛔ SUSPENDED (Suspended until 2 Jan); Jacquet — 🟨 2 from a ban (3/5); Mac Allister — ⚠ 5/5 yellows — at the threshold, check the ban was served; Munoz — 🟨 2 from a ban (3/5); Araujo — ⚠ 5/5 yellows — at the threshold, check the ban was served; Barcola — 🟨 **ONE FROM A BAN** (4/5 before GW19) [FPL]
**Goal timing & game state (F17, 17 league matches):** goals after 75′ — for 6/24 (25%), against 4/17 (24%) · scored first 9, conceded first 6 (35% of matches), goalless 2 · points from losing positions 5 of 18 (6 matches behind at some point) · points from winning positions 26 of 30 (10 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Jacquet (DEF) 9.3/90, hit 9/17; Virgil (DEF) 9.2/90, hit 7/14; Araujo (DEF) 9.1/90, hit 6/16; Nyoni (MID) 14.4/90, hit 3/15; Mac Allister (MID) 11.4/90, hit 3/16; Szoboszlai (MID) 8.5/90, hit 2/15
**Manager tenure (F13, SofaScore):** Andoni Iraola since 01 Jul 2026 · 26 matches in charge, all competitions (15W 6D 5L) · 17 league matches this season · contract to 30 Jun 2028 · previous club Bournemouth · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Everton — last 4: Nov 2026 Premier League Everton 1–1 Liverpool FC (yellows 2–1, xG 0.71–1.59); Apr 2026 Premier League Everton 1–2 Liverpool FC (yellows 2–0, xG 1.00–1.45); Sep 2025 Premier League Liverpool FC 2–1 Everton (yellows 2–3, xG 0.90–0.70); Apr 2025 Premier League Liverpool FC 1–0 Everton (yellows 2–2, xG 1.47–0.67) · 14 yellows in 4 | v Manchester United — last 4: Nov 2026 Premier League Liverpool FC 4–0 Manchester United (yellows 1–0, reds 0–1, xG 4.35–0.65); May 2026 Premier League Manchester United 3–2 Liverpool FC (yellows 2–2, xG 2.34–0.88); Oct 2025 Premier League Liverpool FC 1–2 Manchester United (yellows 0–2, xG 2.74–1.34); Jan 2025 Premier League Liverpool FC 2–2 Manchester United (yellows 2–4, xG 2.82–1.05) · 13 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 57.8%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 3.0/match (line height), fast breaks 1.8/match (season), both sides' xG 3.35/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 13 (permanent 9, loan 1, free 0, loan returns 3) · out 12 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 17 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 32.05 | 3 | Big chances against | 36 | 5 |
| xGOT | 26.63 | 6 | Box shots against | 140 | 9 |
| xA | 21.78 | 3 | Corners against | 70 | 4 |
| Shots | 305 | 3 | Crosses faced | 266 | 8 |
| SoT | 91 | 4 | Dribbled past | 107 | 3 |
| Big chances | 46 | 8 | Errors→shot | 12 | 8 |
| Shots in box | 197 | 3 | GK goals prevented | 0.95 | 7 |
| Corners | 113 | 2 | Clearances | 456 | 12 |
| Crosses | 363 | 3 | Tackles | 253 | 14 |
| Fast breaks | 31 | 2 | Interceptions | 162 | 7 |
| FK shots | 14 | 1 | Def. contributions | 935 | 13 |
| Possession % | 55.18 | 5 | Aerial % | 55.74 | 1 |
| Pass % | 83.35 | 8 | Duel % | 50.36 | 9 |
| Long balls | 656 | 4 | Fouls | 228 | 18 |
| Dribbles | 162 | 2 | Yellows | 40 | 16 |
| Shots against | 227 | 10 | Km covered | 1885 | 20 |
| SoT against | 65 | 6 | Sprints | 2215 | 1 |
Per match: xG 1.89 · xGOT 1.57 · shots 17.9 · shots against 13.4 · big chances 2.7 for / 2.1 against · corners 6.6 / 4.1 · crosses 21.4 / 15.6 · possession 55.2%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12 | A | Everton | 1–1 | 1.59/— | 0.71/— | 64 | 21/14 | 3/4 | 11/7 | 7/5 | 1/1 | 9/5 | 30/7 v 17/2 | 2/2 |
| 13 | H | Sunderland | 2–1 | 2.68/— | 0.72/— | 69 | 27/10 | 7/2 | 15/8 | 9/3 | 5/1 | 10/2 | 41/8 v 12/5 | 2/1 |
| 14 | A | Chelsea | 0–3 | 0.65/— | 2.76/— | 46 | 9/23 | 2/10 | 5/17 | 4/6 | 1/4 | 3/7 | 9/5 v 15/2 | 1/2 |
| 15 | H | Leeds United | 0–0 | 2.40/— | 1.16/— | 52 | 18/12 | 7/1 | 15/6 | 5/2 | 6/2 | 9/3 | 20/5 v 18/3 | 7/2 |
| 16 | H | Tottenham Hotspur | 2–1 | 1.65/— | 1.34/— | 47 | 21/18 | 7/7 | 14/11 | 6/5 | 4/3 | 7/5 | 16/3 v 19/5 | 1/2 |
| 17 | A | Hull City | 1–1 | 2.91/— | 1.56/— | 69 | 21/11 | 7/3 | 15/7 | 5/2 | 3/2 | 8/2 | 31/14 v 16/3 | 5/0 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12 | A | Everton | 1–1 | 4-2-3-1 | 8/13 | 1/2 | 0/0 | 581/326 | 71/34 | Gakpo (Muscle Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury; doubtful) | Tarkowski (ban (red)) | Michael Oliver |
| 13 | H | Sunderland | 2–1 | 4-2-3-1 | 6/8 | 1/1 | 0/0 | 562/257 | 60/60 | Gakpo (Muscle Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury) | Meunier (ban (red)), Brobbey (Physical Discomfort), Ballard (Hamstring Injury), Fée (Physical Discomfort), Xhaka (Muscle Injury), Diarra (Muscle Injury), Mundle (Knee Injury), Alderete (Illness; doubtful) | Lewis Smith |
| 14 | A | Chelsea | 0–3 | 4-2-3-1 | 13/13 | 5/4 | 1/0 | 426/494 | 36/50 | Gakpo (Muscle Injury), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Frimpong (Illness), Gravenberch (Heel Injury) | Anselmino (Knock Injury), Hato (Knock Injury), Pedro (Muscle Injury), Lacroix (Hamstring Injury), James (Knee Injury) | Simon Hooper |
| 15 | H | Leeds United | 0–0 | 4-2-3-1 | 17/8 | 2/1 | 0/0 | 446/421 | 53/65 | Barcola (ban (cards)), Allister (ban (yellows)), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury), Dijk (Physical Discomfort; doubtful) | Aaronson (Foot Injury), Joseph (Knee Injury), Okafor (Calf Injury) | Stuart Attwell |
| 16 | H | Tottenham Hotspur | 2–1 | 4-2-3-1 | 13/13 | 4/3 | 0/0 | 440/489 | 58/52 | Gravenberch (Heel Injury), Endo (Muscle Injury), Dijk (Knee Injury; doubtful) | Williams-Barnett (Muscle Cramps), Mudryk (Ankle Injury), Adarabioyo (injury) | Chris Kavanagh |
| 17 | A | Hull City | 1–1 | 4-3-3 | 10/8 | 1/3 | 0/0 | 572/255 | 88/44 | Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury), Endo (Muscle Injury) | Matazo (Cruciate Ligament Injury), Stroud (Abdominal Injury), Morita (Muscle Injury), Coyle (Concussion), Targett (Ankle Injury), McBurnie (Muscle Injury), Giles (Calf Injury), Iroegbunam (Hamstring Injury) | Darren England |
Per match: fouls 13.4 / 10.1 · yellows 2.47 / 2.24 · reds 2 / 3 (season) · offsides forced 2.6, committed 1.8 · crosses attempted 21.4 / faced 15.6. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (9): xG 1.92 for / 1.16 against per match · Away (8): xG 1.84 / 1.45. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW17 A v Hull City 1–1 (Sat 26 Dec 17:30 UTC) — formation 4-3-3
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Alisson | G | 90 | 6.7 | 0.00 | 0.00 | 0 | 0 | 1 | 0 | 26 |
| Jeremie Frimpong | D | 71 | 6.7 | 0.00 | 0.12 | 1 | 0 | 6 | 8 | 64 |
| Joe Gomez | D | 90 | 7.5 | 0.05 | 0.08 | 1 | 1 | 11 | 1 | 87 |
| Jérémy Jacquet | D | 90 | 7.1 | 0.00 | 0.01 | 0 | 0 | 7 | 0 | 89 |
| Miloš Kerkez | D | 83 | 6.9 | 0.00 | 0.09 | 1 | 0 | 6 | 3 | 72 |
| Dominik Szoboszlai | M | 90 | 8.1 | 0.36 | 0.55 | 5 | 3 | 6 | 6 | 94 |
| Trey Nyoni | M | 90 | 7.2 | 0.05 | 0.04 | 2 | 1 | 4 | 0 | 96 |
| Alexis Mac Allister | M | 90 | 7.1 | 0.57 | 0.06 | 1 | 4 | 2 | 0 | 62 |
| Rio Ngumoha | F | 82 | 9.2 | 0.13 | 0.95 | 3 | 3 | 0 | 4 | 51 |
| Alexander Isak | F | 90 | 6.5 | 1.63 | 0.14 | 0 | 7 | 2 | 1 | 44 |
| Víctor Muñoz | F | 88 | 6.3 | 0.07 | 0.05 | 1 | 1 | 4 | 1 | 60 |
Subs used: Florian Wirtz (19'), Federico Chiesa (8'), Kostas Tsimikas (13'), Lewis Koumas (2')
Goals: 45' Alexis Mac Allister (assist Dominik Szoboszlai) [own]; 60' John Egan (assist Sorba Thomas) [opp]
Substitutions (own): 71' Florian Wirtz for Jeremie Frimpong; 82' Federico Chiesa for Rio Ngumoha; 83' Kostas Tsimikas for Miloš Kerkez; 88' Lewis Koumas for Víctor Muñoz
Cards: 38' Brooke Norton-Cuffy (yellow, opp); 77' Regan Slater (yellow, opp); 82' Miloš Kerkez (yellow, own); 90' Lucas Gourna-Douath (yellow, opp)
**Baseline XI change vs GW16 (4-2-3-1 → 4-3-3):** in — Jeremie Frimpong, Joe Gomez, Rio Ngumoha, Víctor Muñoz; out — Bradley Barcola, Cody Gakpo, Florian Wirtz, Ronald Araújo.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 12 | A Everton | 5' | FOR | Dominik Szoboszlai | Florian Wirtz | [no Understat] | — |
| 12 | A Everton | 25' | AGAINST | Jeremie Frimpong | — | own goal | — |
| 13 | H Sunderland | 9' | FOR | Florian Wirtz | Víctor Muñoz | [no Understat] | — |
| 13 | H Sunderland | 33' | AGAINST | Wilson Isidor | Trai Hume | [no Understat] | — |
| 13 | H Sunderland | 90' | FOR | Bradley Barcola | — | [no Understat] | — |
| 14 | A Chelsea | 17' | AGAINST | Moisés Caicedo | Pedro Neto | [no Understat] | — |
| 14 | A Chelsea | 82' | AGAINST | Emmanuel Emegha | — | [no Understat] | — |
| 14 | A Chelsea | 87' | AGAINST | Estêvão | Moisés Caicedo | [no Understat] | — |
| 16 | H Tottenham Hotspur | 37' | FOR | Cody Gakpo | Florian Wirtz | [no Understat] | — |
| 16 | H Tottenham Hotspur | 55' | AGAINST | James Maddison | Mohammed Kudus | [no Understat] | — |
| 16 | H Tottenham Hotspur | 83' | FOR | Cody Gakpo | Bradley Barcola | [no Understat] | — |
| 17 | A Hull City | 45' | FOR | Alexis Mac Allister | Dominik Szoboszlai | [no Understat] | — |
| 17 | A Hull City | 60' | AGAINST | John Egan | Sorba Thomas | [no Understat] | — |
Scored 24: [no Understat] 13, open play 9, penalty 1, own goal 1 · Conceded 17: open play 7, [no Understat] 7, penalty 2, own goal 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW16 FOR v Tottenham Hotspur 37' Cody Gakpo (assist Florian Wirtz): — no commentary line — · before: 36' Andy Robertson (Tottenham Hotspur) wins a free kick on the left wing. ‹ 36' Foul by Bradley Barcola (Liverpool). ‹ 35' Jan Paul van Hecke (Tottenham Hotspur) wins a free kick in the defensive half.
- GW16 AG v Tottenham Hotspur 55' James Maddison (assist Mohammed Kudus.Goal confirmed): — no commentary line — · before: 53' Attempt saved. Mathys Tel (Tottenham Hotspur) right footed shot from outside the box is sav ‹ 53' Corner, Tottenham Hotspur. Conceded by Alisson Becker. ‹ 51' Offside, Tottenham Hotspur. Dominic Solanke is caught offside.
- GW16 FOR v Tottenham Hotspur 83' Cody Gakpo (assist Bradley Barcola): — no commentary line — · before: 81' Jeremie Frimpong (Liverpool) hits the bar with a right footed shot from the right side of t ‹ 81' Foul by Bradley Barcola (Liverpool). ‹ 81' Destiny Udogie (Tottenham Hotspur) wins a free kick in the defensive half.
- GW17 FOR v Hull City 45+1' Alexis Mac Allister (assist Dominik Szoboszlai): — no commentary line — · before: 45' Corner, Liverpool. Conceded by Lucas Gourna-Douath. ‹ 45' Corner, Liverpool. Conceded by Semi Ajayi. ‹ 45' Fourth official has announced 1 minutes of added time.
- GW17 AG v Hull City 60' John Egan (assist Sorba Thomas): — no commentary line — · before: 59' Delay in match because of an injury Joe Gomez (Liverpool). ‹ 59' Delay over. They are ready to continue. ‹ 54' Delay over. They are ready to continue.

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW12 A v Everton 25' Jeremie Frimpong [OG]: Jeremie Frimpong own goal [CONFIRMED — SofaScore]
  · GW12 other flags: Alisson errorLeadToAShot 1; Miloš Kerkez lastManTackle 1
- GW13 H v Sunderland 33' Wilson Isidor: no structured culprit — reports only
- GW14 A v Chelsea 17' Moisés Caicedo: no structured culprit — reports only
- GW14 A v Chelsea 82' Emmanuel Emegha: no structured culprit — reports only
- GW14 A v Chelsea 87' Estêvão: no structured culprit — reports only
  · GW14 other flags: Miloš Kerkez errorLeadToAShot 1; Jérémy Jacquet errorLeadToAShot 1
- GW16 H v Tottenham Hotspur 55' James Maddison: no structured culprit — reports only
  · GW16 other flags: Trey Nyoni errorLeadToAShot 1
- GW17 A v Hull City 60' John Egan: no structured culprit — reports only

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

**Corners (E10 data layer):** observed takers GW1–17 [CONFIRMED — LiveScore Block L, 90 corners; side L/R as LiveScore records it; foot from SofaScore]: Dominik Szoboszlai 39 (19L/20R, 3 short, right foot); Konstantinos Tsimikas 20 (7L/13R, 3 short, left foot); Alexis Mac Allister 12 (5L/7R, 5 short, right foot); Florian Wirtz 10 (7L/3R, 2 short, right foot). First contact on corners that ended in a shot (Understat) — for: Alexander Isak 4 (4 headed), Alexis Mac Allister 4 (3 headed), Cody Gakpo 2 (1 headed), Víctor Muñoz 2 (1 headed), Florian Wirtz 2 · against (who beat them): Joshua King 2, Elliot Anderson 2, Murillo 1 (1 headed), Calvin Bassey 1 (1 headed), Ryan Christie 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 43.3 (rank 4 of 20, 1 = highest line) · block length 23.1 (rank 17, 1 = most compact) · width 67.3. Per match: GW12 A v Everton 4-2-3-1: back line 45, front 63, length 18, width 67 (64% poss); GW13 H v Sunderland 4-2-3-1: back line 46, front 69, length 23, width 68 (69% poss); GW14 A v Chelsea 4-2-3-1: back line 36, front 58, length 22, width 65 (46% poss); GW15 H v Leeds United 4-2-3-1: back line 38, front 65, length 27, width 62 (52% poss); GW16 H v Tottenham Hotspur 4-2-3-1: back line 44, front 63, length 19, width 64 (47% poss); GW17 A v Hull City 4-3-3: back line 47, front 71, length 24, width 71 (69% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 1.71/match and 2.3 pts/match v 1.92 and 1.6 against the rest → **struggles — chance creation drops** (threshold: xG v LB at least 90% of the rest). GW2 H v Nottingham Forest 2–2, xG 1.75, box shots 8, poss 69%; GW3 A v Ipswich Town 2–0, xG 0.69, box shots 5, poss 55%; GW13 H v Sunderland 2–1, xG 2.68, box shots 15, poss 69%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Wirtz 6, Szoboszlai 5, Ngumoha 1** · FPL editorial order: Szoboszlai #1, Mac Allister #2, Wirtz #3
- Direct free-kick shooters: **Szoboszlai 6, Allister 2** · FPL order: Szoboszlai #1, Wirtz #2, Mac Allister #3
- Penalties taken: **Szoboszlai 1** · FPL order: Szoboszlai #1, Isak #2, Gakpo #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Szoboszlai 2, Jacquet 1, Wirtz 1**
- Corner targets (headed shots from corners): **Isak 4, Allister 3, Muñoz 1, Gakpo 1** · corner shots 21
- **DISAGREEMENT:** observed corner taker Florian Wirtz (6) v FPL #1 Szoboszlai — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Cody Gakpo 8 (0.92/90, percentile 98, 782 min); Florian Wirtz 10 (0.67/90, percentile 95, 1345 min); Alexis Mac Allister 7 (0.53/90, percentile 91, 1191 min) · club total 33 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 374 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 7, field tilt 70.5, possession 60%, box entries 9, direct speed 2.2, SCA 50; GW2: PPDA 4.89, field tilt 72.8, possession 68.3%, box entries 12, direct speed 1.97, SCA 26; GW3: PPDA 10.88, field tilt 58, possession 54.1%, box entries 8, direct speed 1.83, SCA 19; GW4: PPDA 9.48, field tilt 63.3, possession 55.5%, box entries 9, direct speed 2.72, SCA 26; GW5: PPDA 9.83, field tilt 44.8, possession 53.4%, box entries 10, direct speed 2.71, SCA 24; GW6: PPDA 9.5, field tilt 35.3, possession 35.4%, box entries 6, direct speed 3.1, SCA 21; GW7: PPDA 7.29, field tilt 68.8, possession 60.1%, box entries 21, direct speed 2.3, SCA 41; GW8: PPDA 16.41, field tilt 39.5, possession 36.5%, box entries 11, direct speed 3.59, SCA 19; GW9: PPDA 6.35, field tilt 61.1, possession 56.4%, box entries 29, direct speed 2.57, SCA 34; GW10: PPDA 10.93, field tilt 46.6, possession 46.4%, box entries 14, direct speed 3.07, SCA 36; GW11: PPDA 6.95, field tilt 85, possession 63.5%, box entries 36, direct speed 2.13, SCA 53; GW12: PPDA 7.96, field tilt 63, possession 63.6%, box entries 19, direct speed 2.02, SCA 42; GW13: PPDA 7.07, field tilt 76.4, possession 68.4%, box entries 21, direct speed 2.87, SCA 54; GW14: PPDA 8.68, field tilt 35.8, possession 46.1%, box entries 10, direct speed 2.32, SCA 17; GW15: PPDA 10.16, field tilt 48.2, possession 51.4%, box entries 17, direct speed 2.9, SCA 34; GW16: PPDA 11.15, field tilt 51.9, possession 47.5%, box entries 11, direct speed 2.97, SCA 38; GW17: PPDA 6.52, field tilt 69.5, possession 67.3%, box entries 20, direct speed 2.68, SCA 41

**Zone 14 (C13, SofaScore heat-map points, 17 league matches):** for 42.1/match (rank 1 of 20) · conceded 23.6/match (rank 17 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 6.6/match · allowed 8.4/match · PPDA 9.2. Per match for/allowed: GW3 6/5; GW4 5/9; GW5 8/8; GW6 3/11; GW7 14/9; GW8 9/16 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Alisson (16, 3/3)
- DEF: Jérémy Jacquet (16, 3/3), Ronald Araújo (12, 2/3), Virgil van Dijk (7, 0/3), Joe Gomez (6, 2/3)
- MID: Dominik Szoboszlai (14, 3/3), Florian Wirtz (13, 2/3), Alexis Mac Allister (12, 2/3), Trey Nyoni (11, 3/3)
- FWD: Alexander Isak (16, 3/3)
- Contested slots: none · Excluded (FPL flag): Miloš Kerkez — Suspended until 2 Jan; Cody Gakpo — Unspecified injury - 75% chance of playing; Bradley Barcola — Unspecified injury - 75% chance of playing; Ryan Gravenberch — Foot injury - Unknown return date
- Absent last match (E12, SofaScore list): Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury), Endo (Muscle Injury)
- Substitutions this season (C3): GW15 80' Joe Gomez→Jeremie Frimpong CARD-RISK; GW15 80' Alexander Isak→Lewis Koumas TACTICAL; GW15 63' Víctor Muñoz→Rio Ngumoha TACTICAL; GW16 90' Florian Wirtz→James McConnell LATE; GW16 88' Bradley Barcola→Joe Gomez LATE; GW16 88' Cody Gakpo→Rio Ngumoha LATE; GW16 78' Dominik Szoboszlai→Jeremie Frimpong TACTICAL; GW16 77' Alexander Isak→Víctor Muñoz TACTICAL; GW17 88' Víctor Muñoz→Lewis Koumas LATE; GW17 83' Miloš Kerkez→Kostas Tsimikas CARD-RISK; GW17 82' Rio Ngumoha→Federico Chiesa TACTICAL; GW17 71' Jeremie Frimpong→Florian Wirtz TACTICAL

### First-choice players and absences (F14) — generated 2026-12-29 07:35 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Alisson | start weight 16 | OK | a | — | — |
| CB | Jérémy Jacquet | start weight 16 | OK | a 100% | Ronald Araújo (DEF, not a CB by heat map) | — |
| CB | Virgil van Dijk | start weight 7 | **OUT** | d 25% — Knee injury - 25% chance of playing | Ronald Araújo (DEF, not a CB by heat map) | +0.5 to attackers facing them (cap +1.0); −0.5 to this club's own defenders |
| xGI #1 | Alexander Isak | xGI 10.58 | OK | a 100% | Dominik Szoboszlai | — |
| xGI #2 | Florian Wirtz | xGI 7.56 | OK | a 100% | Dominik Szoboszlai | — |
| Penalties #1 (FPL) | Szoboszlai | FPL order | OK | a 100% | Isak | — |
| Direct FK #1 (FPL) | Szoboszlai | FPL order | OK | a 100% | Wirtz | — |
| Corners (observed) | Dominik Szoboszlai | 39 corners taken | OK | a 100% | Konstantinos Tsimikas | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 A Newcastle United: all started · GW2 H Nottingham Forest: all started · GW3 A Ipswich Town: all started · GW4 H Fulham: all started · GW5 A Bournemouth: all started · GW6 H Manchester City: Alexander Isak (Thigh Injury) · GW7 A Brentford: all started · GW8 H Brighton & Hove Albion: all started · GW9 H Arsenal: all started · GW10 A Crystal Palace: all started · GW11 H Manchester United: all started · GW12 A Everton: all started · GW13 H Sunderland: all started · GW14 A Chelsea: all started · GW15 H Leeds United: Virgil van Dijk (Physical Discomfort) · GW16 H Tottenham Hotspur: Virgil van Dijk (Knee Injury) · GW17 A Hull City: Virgil van Dijk (did not start), Florian Wirtz (did not start)

### Next fixtures (all competitions)
- Wed 30 Dec 20:15 UTC · Premier League R18 · A v Aston Villa
- Sat 02 Jan 15:00 UTC · Premier League R19 · H v Coventry City
- Tue 05 Jan 20:15 UTC · Premier League R20 · A v Sunderland
- Sat 09 Jan 17:15 UTC · FA Cup R3 · A v Nottingham Forest
- Wed 13 Jan 20:00 UTC · EFL Cup R28 · H v Crystal Palace
- Sat 16 Jan 15:00 UTC · Premier League R21 · H v Crystal Palace

### FPL availability flags (players with league minutes this season)
Virgil — Knee injury - 25% chance of playing (25%); Kerkez — Suspended until 2 Jan (0%); Gakpo — Unspecified injury - 75% chance of playing (75%); Gravenberch — Foot injury - Unknown return date (0%); Barcola — Unspecified injury - 75% chance of playing (75%)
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
- GW15 H Leeds United 0–0 · xG 2.40–1.16 · poss 52% · 4-2-3-1 · scorers: none
- GW16 H Tottenham Hotspur 2–1 · xG 1.65–1.34 · poss 47% · 4-2-3-1 · scorers: Cody Gakpo 37', Cody Gakpo 83'
- GW17 A Hull City 1–1 · xG 2.91–1.56 · poss 69% · 4-3-3 · scorers: Alexis Mac Allister 45'
### Corner takers observed (LiveScore Block L)
- Dominik Szoboszlai: 39 corners (19 left, 20 right, 3 short)
- Konstantinos Tsimikas: 20 corners (7 left, 13 right, 3 short)
- Alexis Mac Allister: 12 corners (5 left, 7 right, 5 short)
- Florian Wirtz: 10 corners (7 left, 3 right, 2 short)
- Cody Gakpo: 6 corners (4 left, 2 right, 1 short)
- Milos Kerkez: 2 corners (0 left, 2 right)
- Luke Chambers: 1 corners (0 left, 1 right)
