# Liverpool FC — data doc
*Feeder-written (2026-12-04 10:29 UTC); do not edit. Narrative: `profiles/teams/liverpool.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-04 10:29 UTC)
**Manager:** Andoni Iraola · **Venue:** Anfield · **SofaScore:** https://www.sofascore.com/football/team/liverpool/44 · **FPL code:** LIV
**Table:** 3rd, 25 pts (7W 4D 2L, GF 21 GA 12) · Home 10th (3-2-2, 10:7) · Away 1st (4-2-0, 11:5)
**Standing context (F15):** 25 league games left · points v 4th +2, v 5th +3, v 17th (last safe) +13, v 18th +16 · goal difference +9
**Suspension watch (D7, all players of the club):** Virgil — 🟨 2 from a ban (3/5); Kerkez — 🟨 2 from a ban (3/5); Mac Allister — 🟨 **ONE FROM A BAN** (4/5 before GW19); Araujo — 🟨 2 from a ban (3/5); Barcola — 🟨 **ONE FROM A BAN** (4/5 before GW19) [FPL]
**Goal timing & game state (F17, 13 league matches):** goals after 75′ — for 5/21 (24%), against 2/12 (17%) · scored first 7, conceded first 5 (38% of matches), goalless 1 · points from losing positions 5 of 15 (5 matches behind at some point) · points from winning positions 22 of 24 (8 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Virgil (DEF) 9.5/90, hit 7/13; Jacquet (DEF) 9.3/90, hit 7/13; Araujo (DEF) 8.3/90, hit 4/13; Mac Allister (MID) 11.3/90, hit 2/13; Szoboszlai (MID) 9.0/90, hit 1/11; Gakpo (MID) 7.0/90, hit 1/8
**Manager tenure (F13, SofaScore):** Andoni Iraola since 01 Jul 2026 · 19 matches in charge, all competitions (12W 4D 3L) · 13 league matches this season · contract to 30 Jun 2028 · previous club Bournemouth · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Everton — last 4: Nov 2026 Premier League Everton 1–1 Liverpool FC (yellows 2–1, xG 0.71–1.59); Apr 2026 Premier League Everton 1–2 Liverpool FC (yellows 2–0, xG 1.00–1.45); Sep 2025 Premier League Liverpool FC 2–1 Everton (yellows 2–3, xG 0.90–0.70); Apr 2025 Premier League Liverpool FC 1–0 Everton (yellows 2–2, xG 1.47–0.67) · 14 yellows in 4 | v Manchester United — last 4: Nov 2026 Premier League Liverpool FC 4–0 Manchester United (yellows 1–0, reds 0–1, xG 4.35–0.65); May 2026 Premier League Manchester United 3–2 Liverpool FC (yellows 2–2, xG 2.34–0.88); Oct 2025 Premier League Liverpool FC 1–2 Manchester United (yellows 0–2, xG 2.74–1.34); Jan 2025 Premier League Liverpool FC 2–2 Manchester United (yellows 2–4, xG 2.82–1.05) · 13 yellows in 4
**Archetype (F5):** used **?** — no code — gap — only 1 of the last 6 GWs have PPDA and possession (needs 3) · signals, last 6 league matches: possession 55.7%, PPDA 17.1 (Understat, 1 matches; lower = harder press), opponent offsides forced 2.5/match (line height), fast breaks 2.0/match (season), both sides' xG 3.42/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 13 (permanent 9, loan 1, free 0, loan returns 3) · out 12 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 13 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 24.43 | 2 | Big chances against | 25 | 5 |
| xGOT | 20.23 | 5 | Box shots against | 99 | 6 |
| xA | 15.88 | 3 | Corners against | 53 | 4 |
| Shots | 236 | 2 | Crosses faced | 198 | 4 |
| SoT | 68 | 3 | Dribbled past | 71 | 2 |
| Big chances | 32 | 10 | Errors→shot | 8 | 7 |
| Shots in box | 148 | 1 | GK goals prevented | 0.65 | 7 |
| Corners | 86 | 2 | Clearances | 341 | 11 |
| Crosses | 287 | 3 | Tackles | 195 | 15 |
| Fast breaks | 26 | 1 | Interceptions | 129 | 4 |
| FK shots | 11 | 1 | Def. contributions | 714 | 12 |
| Possession % | 55.69 | 5 | Aerial % | 57.87 | 1 |
| Pass % | 84.02 | 8 | Duel % | 51.10 | 6 |
| Long balls | 497 | 4 | Fouls | 175 | 16 |
| Dribbles | 117 | 3 | Yellows | 29 | 14 |
| Shots against | 163 | 7 | Km covered | 1439 | 20 |
| SoT against | 44 | 4 | Sprints | 1682 | 1 |
Per match: xG 1.88 · xGOT 1.56 · shots 18.2 · shots against 12.5 · big chances 2.5 for / 1.9 against · corners 6.6 / 4.1 · crosses 22.1 / 15.2 · possession 55.7%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8 | H | Brighton & Hove Albion | 2–0 | 1.20/1.28 | 1.32/1.31 | 36 | 13/17 | 4/1 | 10/10 | 3/7 | 1/1 | 4/2 | 5/2 v 23/5 | 3/3 |
| 9 | H | Arsenal | 0–1 | 1.05/— | 0.98/— | 56 | 17/10 | 0/3 | 14/6 | 9/3 | 1/2 | 7/4 | 33/5 v 10/4 | 3/2 |
| 10 | A | Crystal Palace | 3–1 | 2.65/— | 2.60/— | 46 | 20/19 | 8/7 | 18/12 | 4/5 | 5/5 | 7/4 | 21/8 v 22/6 | 3/0 |
| 11 | H | Manchester United | 4–0 | 4.35/— | 0.65/— | 63 | 28/10 | 11/3 | 19/4 | 10/2 | 9/0 | 15/5 | 23/3 v 12/3 | 2/2 |
| 12 | A | Everton | 1–1 | 1.59/— | 0.71/— | 64 | 21/14 | 3/4 | 11/7 | 7/5 | 1/1 | 9/5 | 30/7 v 17/2 | 2/2 |
| 13 | H | Sunderland | 2–1 | 2.68/— | 0.72/— | 69 | 27/10 | 7/2 | 15/8 | 9/3 | 5/1 | 10/2 | 41/8 v 12/5 | 2/1 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8 | H | Brighton & Hove Albion | 2–0 | 4-2-3-1 | 13/9 | 0/2 | 0/0 | 326/579 | 57/77 | Bradley (Knee Injury), Szoboszlai (Hamstring Injury), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Frimpong (Hamstring Injury), Muñoz (injury; doubtful) | Ferguson (Ankle Injury), Azeez (Muscle Injury), Mitoma (Hamstring Injury), Tzimas (Cruciate Ligament Injury), Minteh (Leg Injury), Yohanna (Knock Injury), Struijk (Lack of Fitness; doubtful) | Samuel Barrott |
| 9 | H | Arsenal | 0–1 | 4-2-3-1 | 18/10 | 4/4 | 0/0 | 464/372 | 72/45 | Bradley (Knee Injury), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Frimpong (Hamstring Injury) | Dowman (ban (red)), Saka (Muscle Injury), Saliba (Back Injury) | Andy Madley |
| 10 | A | Crystal Palace | 3–1 | 4-2-3-1 | 18/10 | 4/2 | 0/0 | 358/420 | 60/60 | Bradley (Knee Injury), Leoni (Cruciate Ligament Injury), Ekitiké (Achilles Tendon Injury), Frimpong (Hamstring Injury), Gravenberch (Heel Injury; doubtful) | Mateta (ban (red)), Riad (Knee Injury), Sarr (Groin Injury), Tomiyasu (Calf Injury) | Tony Harrington |
| 11 | H | Manchester United | 4–0 | 4-2-3-1 | 15/7 | 1/0 | 0/1 | 581/341 | 70/31 | Gakpo (injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury; doubtful) | Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury) | Samuel Barrott |
| 12 | A | Everton | 1–1 | 4-2-3-1 | 8/13 | 1/2 | 0/0 | 581/326 | 71/34 | Gakpo (Muscle Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury; doubtful) | Tarkowski (ban (red)) | Michael Oliver |
| 13 | H | Sunderland | 2–1 | 4-2-3-1 | 6/8 | 1/1 | 0/0 | 562/257 | 60/60 | Gakpo (Muscle Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury) | Meunier (ban (red)), Brobbey (Physical Discomfort), Ballard (Hamstring Injury), Fée (Physical Discomfort), Xhaka (Muscle Injury), Diarra (Muscle Injury), Mundle (Knee Injury), Alderete (Illness; doubtful) | Lewis Smith |
Per match: fouls 13.5 / 9.9 · yellows 2.31 / 2.08 · reds 1 / 3 (season) · offsides forced 2.3, committed 1.9 · crosses attempted 22.1 / faced 15.2. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (7): xG 1.89 for / 1.14 against per match · Away (6): xG 1.87 / 1.22. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW13 H v Sunderland 2–1 (Wed 02 Dec 19:30 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Alisson | G | 90 | 6 | 0.00 | 0.00 | 0 | 0 | 0 | 0 | 29 |
| Ronald Araújo | D | 85 | 6.7 | 0.07 | 0.02 | 0 | 2 | 5 | 1 | 66 |
| Jérémy Jacquet | D | 90 | 7.3 | 0.30 | 0.03 | 1 | 2 | 10 | 1 | 96 |
| Virgil van Dijk | D | 90 | 8 | 0.07 | 0.06 | 0 | 2 | 8 | 0 | 91 |
| Kostas Tsimikas | D | 63 | 6.9 | 0.00 | 0.06 | 0 | 0 | 3 | 5 | 51 |
| Dominik Szoboszlai | M | 90 | 7.2 | 0.19 | 0.31 | 2 | 6 | 2 | 11 | 96 |
| Trey Nyoni | M | 63 | 6.9 | 0.11 | 0.06 | 1 | 4 | 6 | 1 | 59 |
| Víctor Muñoz | M | 78 | 6.9 | 0.29 | 0.08 | 2 | 3 | 1 | 2 | 44 |
| Florian Wirtz | M | 90 | 8.5 | 0.23 | 0.19 | 5 | 2 | 2 | 8 | 87 |
| Rio Ngumoha | M | 63 | 7.8 | 0.00 | 0.57 | 2 | 0 | 1 | 3 | 47 |
| Alexander Isak | F | 90 | 6.1 | 0.60 | 0.00 | 0 | 1 | 2 | 0 | 11 |
Subs used: Miloš Kerkez (27'), Alexis Mac Allister (27'), Bradley Barcola (27'), Lewis Koumas (12'), Jeremie Frimpong (14')
Goals: 9' Florian Wirtz (assist Víctor Muñoz) [own]; 33' Wilson Isidor (assist Trai Hume) [opp]; 90' Bradley Barcola [own]
Substitutions (own): 63' Bradley Barcola for Rio Ngumoha; 63' Miloš Kerkez for Kostas Tsimikas; 63' Alexis Mac Allister for Trey Nyoni; 78' Lewis Koumas for Víctor Muñoz; 85' Jeremie Frimpong for Ronald Araújo
Cards: 21' Trey Nyoni (yellow, own); 45' Noah Sadiki (yellow, opp)
**Baseline XI change vs GW12 (4-2-3-1 → 4-2-3-1):** in — Kostas Tsimikas, Ronald Araújo, Trey Nyoni, Víctor Muñoz; out — Alexis Mac Allister, Bradley Barcola, Jeremie Frimpong, Miloš Kerkez.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 8 | H Brighton & Hove Albion | 17' | FOR | Pascal Groß | — | own goal | — |
| 8 | H Brighton & Hove Albion | 21' | FOR | Alexander Isak | Bradley Barcola | open play | 0.60 |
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
Scored 21: [no Understat] 10, open play 9, penalty 1, own goal 1 · Conceded 12: open play 7, penalty 2, [no Understat] 2, own goal 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW11 FOR v Manchester United 10' Dominik Szoboszlai: — no commentary line — · before: 8' Alexander Isak (Liverpool) wins a free kick in the attacking half. ‹ 8' Foul by Leny Yoro (Manchester United). ‹ 8' Leny Yoro (Manchester United) is shown the red card.
- GW11 FOR v Manchester United 13' Florian Wirtz (assist Rio Ngumoha): — no commentary line — · before: 12' Attempt missed. Kobbie Mainoo (Manchester United) right footed shot from outside the box mi ‹ 10' Goal! Liverpool 1, Manchester United 0. Dominik Szoboszlai (Liverpool) from a free kick wit ‹ 8' Alexander Isak (Liverpool) wins a free kick in the attacking half.
- GW11 FOR v Manchester United 66' Rio Ngumoha (assist Bradley Barcola): — no commentary line — · before: 65' Substitution, Manchester United. Mason Mount replaces Youri Tielemans. ‹ 65' Substitution, Manchester United. Noussair Mazraoui replaces Patrick Dorgu. ‹ 64' Attempt blocked. Rio Ngumoha (Liverpool) right footed shot from the left side of the box is
- GW11 FOR v Manchester United 82' Victor Munoz (assist Florian Wirtz): — no commentary line — · before: 81' Corner, Liverpool. Conceded by Diogo Dalot. ‹ 79' Attempt missed. Joshua Zirkzee (Manchester United) header from the centre of the box misses ‹ 79' Attempt saved. Bruno Fernandes (Manchester United) right footed shot from outside the box i
- GW12 FOR v Everton 5' Dominik Szoboszlai (assist Florian Wirtz): — no commentary line — · before: 4' Attempt missed. Thierno Barry (Everton) header from the centre of the box misses to the righ ‹ 3' Attempt saved. James Garner (Everton) right footed shot from outside the box is saved in the ‹ 3' Corner, Everton. Conceded by Alisson Becker.
- GW12 FOR v Everton 25' Jeremie Frimpong [OG]: — no commentary line —

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW9 H v Arsenal 16' Kai Havertz: Alisson error leading to the goal [CONFIRMED — SofaScore error flag]; Jérémy Jacquet error leading to the goal [CONFIRMED — SofaScore error flag]
  · GW9 other flags: Bradley Barcola errorLeadToAShot 1
- GW10 A v Crystal Palace 90' Eddie Nketiah [pen]: Miloš Kerkez conceded the penalty [CONFIRMED — SofaScore]
  · GW10 other flags: Virgil van Dijk lastManTackle 1; Jérémy Jacquet errorLeadToAShot 1
- GW12 A v Everton 25' Jeremie Frimpong [OG]: Jeremie Frimpong own goal [CONFIRMED — SofaScore]
  · GW12 other flags: Alisson errorLeadToAShot 1; Miloš Kerkez lastManTackle 1
- GW13 H v Sunderland 33' Wilson Isidor: no structured culprit — reports only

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

**Corners (E10 data layer):** observed takers GW1–13 [CONFIRMED — LiveScore Block L, 90 corners; side L/R as LiveScore records it; foot from SofaScore]: Dominik Szoboszlai 39 (19L/20R, 3 short, right foot); Konstantinos Tsimikas 20 (7L/13R, 3 short, left foot); Alexis Mac Allister 12 (5L/7R, 5 short, right foot); Florian Wirtz 10 (7L/3R, 2 short, right foot). First contact on corners that ended in a shot (Understat) — for: Alexander Isak 4 (4 headed), Alexis Mac Allister 4 (3 headed), Cody Gakpo 2 (1 headed), Víctor Muñoz 2 (1 headed), Florian Wirtz 2 · against (who beat them): Joshua King 2, Elliot Anderson 2, Murillo 1 (1 headed), Calvin Bassey 1 (1 headed), Ryan Christie 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 43.9 (rank 4 of 20, 1 = highest line) · block length 23.1 (rank 19, 1 = most compact) · width 67.9. Per match: GW8 H v Brighton & Hove Albion 4-2-3-1: back line 37, front 56, length 19, width 67 (36% poss); GW9 H v Arsenal 4-2-3-1: back line 46, front 68, length 23, width 62 (56% poss); GW10 A v Crystal Palace 4-2-3-1: back line 42, front 63, length 21, width 65 (46% poss); GW11 H v Manchester United 4-2-3-1: back line 50, front 72, length 23, width 69 (63% poss); GW12 A v Everton 4-2-3-1: back line 45, front 63, length 18, width 67 (64% poss); GW13 H v Sunderland 4-2-3-1: back line 46, front 69, length 23, width 68 (69% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 1.71/match and 2.3 pts/match v 1.93 and 1.8 against the rest → **struggles — chance creation drops** (threshold: xG v LB at least 90% of the rest). GW2 H v Nottingham Forest 2–2, xG 1.75, box shots 8, poss 69%; GW3 A v Ipswich Town 2–0, xG 0.69, box shots 5, poss 55%; GW13 H v Sunderland 2–1, xG 2.68, box shots 15, poss 69%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Wirtz 6, Szoboszlai 5, Ngumoha 1** · FPL editorial order: Szoboszlai #1, Mac Allister #2, Wirtz #3
- Direct free-kick shooters: **Szoboszlai 6, Allister 2** · FPL order: Szoboszlai #1, Wirtz #2, Mac Allister #3
- Penalties taken: **Szoboszlai 1** · FPL order: Szoboszlai #1, Isak #2, Gakpo #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Szoboszlai 2, Jacquet 1, Wirtz 1**
- Corner targets (headed shots from corners): **Isak 4, Allister 3, Muñoz 1, Gakpo 1** · corner shots 21
- **DISAGREEMENT:** observed corner taker Florian Wirtz (6) v FPL #1 Szoboszlai — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Florian Wirtz 7 (0.65/90, percentile 96, 974 min); Cody Gakpo 4 (0.60/90, percentile 94, 604 min); Alexis Mac Allister 5 (0.49/90, percentile 90, 920 min); Trey Nyoni 1 (0.33/90, percentile 80, 273 min) · club total 23 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 345 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 7, field tilt 70.5, possession 60%, box entries 9, direct speed 2.2, SCA 50; GW2: PPDA 4.89, field tilt 72.8, possession 68.3%, box entries 12, direct speed 1.97, SCA 26; GW3: PPDA 10.88, field tilt 58, possession 54.1%, box entries 8, direct speed 1.83, SCA 19; GW4: PPDA 9.48, field tilt 63.3, possession 55.5%, box entries 9, direct speed 2.72, SCA 26; GW5: PPDA 9.83, field tilt 44.8, possession 53.4%, box entries 10, direct speed 2.71, SCA 24; GW6: PPDA 9.5, field tilt 35.3, possession 35.4%, box entries 6, direct speed 3.1, SCA 21; GW7: PPDA 7.29, field tilt 68.8, possession 60.1%, box entries 21, direct speed 2.3, SCA 41; GW8: PPDA 16.41, field tilt 39.5, possession 36.5%, box entries 11, direct speed 3.59, SCA 19; GW9: PPDA 6.35, field tilt 61.1, possession 56.4%, box entries 29, direct speed 2.57, SCA 34; GW10: PPDA 10.93, field tilt 46.6, possession 46.4%, box entries 14, direct speed 3.07, SCA 36; GW11: PPDA 6.95, field tilt 85, possession 63.5%, box entries 36, direct speed 2.13, SCA 53; GW12: PPDA 7.96, field tilt 63, possession 63.6%, box entries 19, direct speed 2.02, SCA 42

**Zone 14 (C13, SofaScore heat-map points, 13 league matches):** for 43.5/match (rank 2 of 20) · conceded 21.8/match (rank 18 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 6.6/match · allowed 8.4/match · PPDA 9.2. Per match for/allowed: GW3 6/5; GW4 5/9; GW5 8/8; GW6 3/11; GW7 14/9; GW8 9/16 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Alisson (16, 3/3)
- DEF: Jérémy Jacquet (16, 3/3), Virgil van Dijk (16, 3/3), Ronald Araújo (13, 2/3), Miloš Kerkez (12, 2/3)
- MID: Florian Wirtz (16, 3/3), Dominik Szoboszlai (13, 3/3), Bradley Barcola (13, 2/3), Alexis Mac Allister (12, 2/3), Víctor Muñoz (6, 1/3)
- FWD: Alexander Isak (15, 3/3)
- Contested slots: none · Excluded (FPL flag): none
- Absent last match (E12, SofaScore list): Gakpo (Muscle Injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury)
- Substitutions this season (C3): GW11 78' Rio Ngumoha→Jeremie Frimpong GAME-STATE; GW11 72' Bradley Barcola→Víctor Muñoz CARD-RISK; GW11 72' Alexis Mac Allister→Trey Nyoni GAME-STATE; GW12 89' Florian Wirtz→Lewis Koumas LATE; GW12 74' Bradley Barcola→Ronald Araújo TACTICAL; GW12 74' Jeremie Frimpong→Víctor Muñoz TACTICAL; GW12 59' Rio Ngumoha→Trey Nyoni TACTICAL; GW13 85' Ronald Araújo→Jeremie Frimpong LATE; GW13 78' Víctor Muñoz→Lewis Koumas TACTICAL; GW13 63' Rio Ngumoha→Bradley Barcola TACTICAL; GW13 63' Kostas Tsimikas→Miloš Kerkez TACTICAL; GW13 63' Trey Nyoni→Alexis Mac Allister CARD-RISK

### First-choice players and absences (F14) — generated 2026-12-04 10:29 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Alisson | start weight 16 | OK | a | — | — |
| CB | Jérémy Jacquet | start weight 16 | OK | a 100% | Ronald Araújo (DEF, not a CB by heat map) | — |
| CB | Virgil van Dijk | start weight 16 | OK | a 100% | Ronald Araújo (DEF, not a CB by heat map) | — |
| xGI #1 | Alexander Isak | xGI 8.00 | OK | a 100% | Bradley Barcola | — |
| xGI #2 | Florian Wirtz | xGI 5.49 | OK | a 100% | Bradley Barcola | — |
| Penalties #1 (FPL) | Szoboszlai | FPL order | OK | a 100% | Isak | — |
| Direct FK #1 (FPL) | Szoboszlai | FPL order | OK | a 100% | Wirtz | — |
| Corners (observed) | Dominik Szoboszlai | 39 corners taken | OK | a 100% | Konstantinos Tsimikas | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 A Newcastle United: all started · GW2 H Nottingham Forest: all started · GW3 A Ipswich Town: all started · GW4 H Fulham: all started · GW5 A Bournemouth: all started · GW6 H Manchester City: Alexander Isak (Thigh Injury) · GW7 A Brentford: all started · GW8 H Brighton & Hove Albion: all started · GW9 H Arsenal: all started · GW10 A Crystal Palace: all started · GW11 H Manchester United: all started · GW12 A Everton: all started · GW13 H Sunderland: all started

### Next fixtures (all competitions)
- Sat 05 Dec 12:30 UTC · Premier League R14 · A v Chelsea
- Wed 09 Dec 20:00 UTC · UEFA Champions League R6 · H v FC Porto
- Sat 12 Dec 15:00 UTC · Premier League R15 · H v Leeds United
- Wed 16 Dec 20:00 UTC · EFL Cup R27 · H v Bournemouth
- Sat 19 Dec 17:30 UTC · Premier League R16 · H v Tottenham Hotspur
- Sat 26 Dec 17:30 UTC · Premier League R17 · A v Hull City

### FPL availability flags (players with league minutes this season)
Gakpo — Calf injury - Expected back 5 Dec (0%); Gravenberch — Foot injury - Unknown return date (0%)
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
### Corner takers observed (LiveScore Block L)
- Dominik Szoboszlai: 39 corners (19 left, 20 right, 3 short)
- Konstantinos Tsimikas: 20 corners (7 left, 13 right, 3 short)
- Alexis Mac Allister: 12 corners (5 left, 7 right, 5 short)
- Florian Wirtz: 10 corners (7 left, 3 right, 2 short)
- Cody Gakpo: 6 corners (4 left, 2 right, 1 short)
- Milos Kerkez: 2 corners (0 left, 2 right)
- Luke Chambers: 1 corners (0 left, 1 right)
