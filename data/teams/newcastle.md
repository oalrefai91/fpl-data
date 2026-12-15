# Newcastle United — data doc
*Feeder-written (2026-12-15 07:41 UTC); do not edit. Narrative: `profiles/teams/newcastle.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-15 07:41 UTC)
**Manager:** Matthias Jaissle · **Venue:** St James' Park · **SofaScore:** https://www.sofascore.com/football/team/newcastle-united/39 · **FPL code:** NEW
**Table:** 10th, 22 pts (6W 4D 5L, GF 21 GA 20) · Home 14th (2-3-3, 10:11) · Away 3rd (4-1-2, 11:9)
**Standing context (F15):** 23 league games left · points v 4th -4, v 5th -3, v 17th (last safe) +9, v 18th +10 · goal difference +1
**Suspension watch (D7, all players of the club):** N.Gonzalez — 🟨 2 from a ban (3/5); Schär — 🟨 2 from a ban (3/5); Burn — 🟨 **ONE FROM A BAN** (4/5 before GW19); J.Ramsey — 🟨 2 from a ban (3/5); J.Murphy — 🟨 2 from a ban (3/5); L.Miley — 🟨 2 from a ban (3/5); Wissa — 🟨 **ONE FROM A BAN** (4/5 before GW19) [FPL]
**Goal timing & game state (F17, 15 league matches):** goals after 75′ — for 4/21 (19%), against 6/20 (30%) · scored first 8, conceded first 7 (47% of matches), goalless 0 · points from losing positions 2 of 21 (7 matches behind at some point) · points from winning positions 21 of 27 (9 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Hall (DEF) 8.6/90, hit 8/15; Botman (DEF) 11.4/90, hit 5/9; Thiaw (DEF) 8.8/90, hit 5/14; Burn (DEF) 10.9/90, hit 4/10; L.Miley (MID) 10.8/90, hit 3/13; N.Gonzalez (MID) 10.3/90, hit 3/11
**Manager tenure (F13, SofaScore):** Matthias Jaissle since 05 Aug 2026 · 18 matches in charge, all competitions (8W 4D 6L) · 15 league matches this season · contract to 30 Jun 2030 · previous club Al-Ahli · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Sunderland — last 4: Dec 2026 Premier League Newcastle United 0–1 Sunderland (yellows 3–3, reds 1–0, xG 1.28–1.02); Mar 2026 Premier League Newcastle United 1–2 Sunderland (yellows 1–6, xG 1.29–2.36); Dec 2025 Premier League Sunderland 1–0 Newcastle United (yellows 5–4, xG 0.30–0.24); Jan 2024 FA Cup Sunderland 0–3 Newcastle United (yellows 4–2, no xG) · 28 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 45.2%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 1.3/match (line height), fast breaks 1.4/match (season), both sides' xG 2.56/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 10 (permanent 9, loan 0, free 0, loan returns 1) · out 13 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 15 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 18.62 | 17 | Big chances against | 31 | 4 |
| xGOT | 17.18 | 17 | Box shots against | 141 | 13 |
| xA | 11.20 | 14 | Corners against | 66 | 6 |
| Shots | 184 | 15 | Crosses faced | 260 | 10 |
| SoT | 51 | 19 | Dribbled past | 111 | 11 |
| Big chances | 32 | 15 | Errors→shot | 16 | 15 |
| Shots in box | 112 | 15 | GK goals prevented | 5.01 | 3 |
| Corners | 78 | 7 | Clearances | 460 | 3 |
| Crosses | 274 | 8 | Tackles | 212 | 17 |
| Fast breaks | 21 | 9 | Interceptions | 113 | 16 |
| FK shots | 5 | 10 | Def. contributions | 854 | 9 |
| Possession % | 48.80 | 11 | Aerial % | 51.91 | 6 |
| Pass % | 78.95 | 15 | Duel % | 48.84 | 16 |
| Long balls | 553 | 6 | Fouls | 192 | 14 |
| Dribbles | 93 | 16 | Yellows | 41 | 19 |
| Shots against | 235 | 15 | Km covered | 1746 | 8 |
| SoT against | 71 | 13 | Sprints | 1836 | 2 |
Per match: xG 1.24 · xGOT 1.15 · shots 12.3 · shots against 15.7 · big chances 2.1 for / 2.1 against · corners 5.2 / 4.4 · crosses 18.3 / 17.3 · possession 48.8%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 10 | A | Fulham | 1–1 | 1.14/— | 0.70/— | 42 | 9/11 | 5/5 | 6/7 | 1/1 | 3/0 | 3/3 | 11/3 v 14/3 | 3/1 |
| 11 | H | Arsenal | 2–2 | 1.71/— | 1.49/— | 34 | 12/13 | 3/4 | 5/10 | 4/1 | 3/4 | 6/3 | 14/2 v 15/1 | 3/3 |
| 12 | A | Brighton & Hove Albion | 1–0 | 1/— | 1.73/— | 35 | 6/26 | 2/8 | 3/12 | 1/7 | 1/2 | 5/3 | 9/2 v 23/6 | 1/4 |
| 13 | H | Manchester United | 2–1 | 1.97/— | 1.40/— | 40 | 12/13 | 5/3 | 11/8 | 2/4 | 4/2 | 4/3 | 18/3 v 10/1 | 0/3 |
| 14 | H | Sunderland | 0–1 | 1.28/— | 1.02/— | 69 | 20/5 | 4/3 | 12/2 | 8/0 | 3/1 | 16/0 | 48/7 v 8/2 | 0/2 |
| 15 | A | Ipswich Town | 3–0 | 1.13/— | 0.78/— | 51 | 12/13 | 3/2 | 8/9 | 3/2 | 2/0 | 4/5 | 23/4 v 16/6 | 1/4 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 10 | A | Fulham | 1–1 | 4-2-3-1 | 13/9 | 2/0 | 0/0 | 380/526 | 36/67 | Ramsey (ban (cards)), Jaouen (Hamstring Injury), Joelinton (Knock Injury) | Cairney (Knee Injury) | Robert Jones |
| 11 | H | Arsenal | 2–2 | 4-2-3-1 | 20/7 | 3/3 | 0/0 | 262/529 | 31/61 | Jaouen (Hamstring Injury), Joelinton (Knock Injury) | Dowman (ban (red)), Saka (Muscle Injury), Zubimendi (Hamstring Injury) | Chris Kavanagh |
| 12 | A | Brighton & Hove Albion | 1–0 | 4-2-3-1 | 12/16 | 4/3 | 0/0 | 278/503 | 51/68 | Jaouen (Hamstring Injury), Joelinton (Knock Injury), Fernández-Pardo (Knock Injury; doubtful), Steur (Illness; doubtful) | Costinha (ban (cards)), Mitoma (Hamstring Injury), Yalcouyé (Appendicitis), O'Riley (Ankle Injury), Dunk (Knock Injury; doubtful) | Simon Hooper |
| 13 | H | Manchester United | 2–1 | 4-2-3-1 | 15/11 | 3/3 | 0/0 | 336/516 | 67/48 | Jaouen (Hamstring Injury), Joelinton (Knock Injury), Fernández-Pardo (Knock Injury), Steur (Illness; doubtful) | Maguire (ban (yellows)), Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury), Mazraoui (Illness; doubtful) | Darren England |
| 14 | H | Sunderland | 0–1 | 4-2-3-1 | 13/16 | 3/3 | 1/0 | 496/232 | 72/37 | Jaouen (Hamstring Injury), Steur (Illness; doubtful) | Meunier (ban (red)), Brobbey (Physical Discomfort), Ballard (Hamstring Injury), Fée (Physical Discomfort), Xhaka (Muscle Injury), Diarra (Muscle Injury), Mundle (Knee Injury), Alderete (Illness; doubtful) | Paul Tierney |
| 15 | A | Ipswich Town | 3–0 | 4-2-3-1 | 11/12 | 2/4 | 0/0 | 429/421 | 64/47 | Dedić (ban (cards)), Livramento (ban (cards)), Jaouen (Hamstring Injury), Willock (Illness; doubtful) | Furlong (Knee Injury), Palacios (Hamstring Injury) | Peter Bankes |
Per match: fouls 12.8 / 11.4 · yellows 2.87 / 2.47 · reds 2 / 0 (season) · offsides forced 1.5, committed 2.5 · crosses attempted 18.3 / faced 17.3. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (8): xG 1.37 for / 1.72 against per match · Away (7): xG 1.09 / 1.35. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW15 A v Ipswich Town 3–0 (Sat 12 Dec 15:00 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Lukáš Horníček | G | 90 | 6.6 | 0.00 | 0.00 | 0 | 0 | 0 | 0 | 29 |
| Lewis Miley | D | 90 | 6.8 | 0.00 | 0.00 | 0 | 0 | 3 | 0 | 55 |
| Malick Thiaw | D | 90 | 7.7 | 0.00 | 0.10 | 1 | 0 | 10 | 1 | 69 |
| Dan Burn | D | 88 | 8.2 | 0.05 | 0.00 | 0 | 1 | 24 | 0 | 66 |
| Lewis Hall | D | 90 | 7.2 | 0.12 | 0.02 | 1 | 2 | 10 | 3 | 80 |
| Jacob Ramsey | M | 88 | 7 | 0.00 | 0.01 | 0 | 0 | 5 | 2 | 58 |
| Nico González | M | 90 | 6.9 | 0.00 | 0.17 | 2 | 0 | 7 | 0 | 74 |
| Jacob Murphy | M | 90 | 8.4 | 0.11 | 0.19 | 2 | 2 | 1 | 12 | 46 |
| Joelinton | M | 61 | 6.9 | 0.02 | 0.07 | 0 | 1 | 3 | 0 | 39 |
| Harvey Barnes | M | 76 | 6.4 | 0.02 | 0.16 | 1 | 1 | 0 | 0 | 34 |
| Matías Fernández-Pardo | F | 76 | 8.9 | 0.74 | 0.15 | 3 | 3 | 1 | 2 | 43 |
Subs used: Aladji Bamba (29'), Bazoumana Touré (14'), William Osula (14'), Sven Botman (2'), Yoane Wissa (2')
Goals: 1' Matías Fernández-Pardo (assist Jacob Murphy) [own]; 7' Matías Fernández-Pardo (assist Jacob Murphy) [own]; 9' Dara O'Shea [own, ownGoal]
Substitutions (own): 61' Aladji Bamba for Joelinton; 76' William Osula for Matías Fernández-Pardo; 76' Bazoumana Touré for Harvey Barnes; 88' Yoane Wissa for Jacob Ramsey; 88' Sven Botman for Dan Burn
Cards: 44' Issa Diop (yellow, opp); 49' Abdoul Ouattara (yellow, opp); 56' Christian Walton (yellow, opp); 59' Dan Burn (yellow, own); 81' Cédric Kipré (yellow, opp); 83' Lewis Miley (yellow, own)
**Baseline XI change vs GW14 (4-2-3-1 → 4-2-3-1):** in — Jacob Murphy, Joelinton, Matías Fernández-Pardo, Nico González; out — Anthony Elanga, Joe Willock, Tino Livramento, William Osula.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 10 | A Fulham | 80' | FOR | Jacob Murphy | — | [no Understat] | — |
| 10 | A Fulham | 83' | AGAINST | Rodrigo Muniz | — | [no Understat] | — |
| 11 | H Arsenal | 33' | AGAINST | Eberechi Eze | Kai Havertz | [no Understat] | — |
| 11 | H Arsenal | 49' | FOR | Harvey Barnes | William Osula | [no Understat] | — |
| 11 | H Arsenal | 62' | FOR | Malick Thiaw | Joe Willock | [no Understat] | — |
| 11 | H Arsenal | 78' | AGAINST | Noni Madueke | Martin Ødegaard | [no Understat] | — |
| 12 | A Brighton & Hove Albion | 8' | FOR | Harvey Barnes | — | penalty | — |
| 13 | H Manchester United | 30' | FOR | Harvey Barnes | Malick Thiaw | [no Understat] | — |
| 13 | H Manchester United | 85' | FOR | Harvey Barnes | Anthony Elanga | [no Understat] | — |
| 13 | H Manchester United | 88' | AGAINST | Luke Shaw | Bryan Mbeumo | [no Understat] | — |
| 14 | H Sunderland | 45' | AGAINST | Trai Hume | — | penalty | — |
| 15 | A Ipswich Town | 1' | FOR | Matías Fernández-Pardo | Jacob Murphy | [no Understat] | — |
| 15 | A Ipswich Town | 7' | FOR | Matías Fernández-Pardo | Jacob Murphy | [no Understat] | — |
| 15 | A Ipswich Town | 9' | FOR | Dara O'Shea | — | own goal | — |
Scored 21: open play 10, [no Understat] 7, corner 1, set piece 1, penalty 1, own goal 1 · Conceded 20: open play 10, [no Understat] 5, penalty 3, own goal 2. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW13 FOR v Manchester United 30' Harvey Barnes (assist Malick Thiaw): — no commentary line — · before: 27' Attempt blocked. Joe Willock (Newcastle United) right footed shot from the right side of th ‹ 27' Corner, Newcastle United. Conceded by Kobbie Mainoo. ‹ 26' Attempt missed. Lewis Miley (Newcastle United) right footed shot from outside the box misse
- GW13 FOR v Manchester United 85' Harvey Barnes (assist Anthony Elanga): — no commentary line — · before: 83' Attempt missed. Harvey Barnes (Newcastle United) left footed shot from the centre of the bo ‹ 82' Nico González (Newcastle United) wins a free kick on the left wing. ‹ 82' Foul by Andrey Santos (Manchester United).
- GW13 AG v Manchester United 88' Luke Shaw (assist Bryan Mbeumo): — no commentary line — · before: 87' Foul by Lewis Miley (Newcastle United). ‹ 87' Kobbie Mainoo (Manchester United) wins a free kick in the defensive half. ‹ 85' Goal! Newcastle United 2, Manchester United 0. Harvey Barnes (Newcastle United) right foote
- GW14 AG v Sunderland 45+5' Trai Hume [pen]: — no commentary line — · before: 45+4' Amar Dedic (Newcastle United) is shown the yellow card for a bad foul. ‹ 45' Penalty Sunderland. Wilson Isidor draws a foul in the penalty area. ‹ 45' Penalty conceded by Amar Dedic (Newcastle United) after a foul in the penalty area.
- GW15 FOR v Ipswich Town 1' Matias Fernandez-Pardo (assist Jacob Murphy): — no commentary line — · before:  First Half begins. ‹  Lineups are announced and players are warming up.
- GW15 FOR v Ipswich Town 7' Matias Fernandez-Pardo (assist Jacob Murphy): — no commentary line — · before: 6' Corner, Ipswich Town. Conceded by Malick Thiaw. ‹ 5' Leif Davis (Ipswich Town) wins a free kick in the defensive half. ‹ 5' Foul by Joelinton (Newcastle United).
- GW15 AG v Ipswich Town 9' Dara O'Shea [OG]: — no commentary line —

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW10 A v Fulham 83' Rodrigo Muniz: no structured culprit — reports only
- GW11 H v Arsenal 33' Eberechi Eze: no structured culprit — reports only
- GW11 H v Arsenal 78' Noni Madueke: Jacob Ramsey [DERIVED — LiveScore: 'fside, Newcastle United. Jacob Ramsey is caught offside.']
  · GW11 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Lewis Hall [CONFIRMED — SofaScore error flag]
  · GW11 other flags: Amar Dedić errorLeadToAShot 1; Lewis Hall errorLeadToAShot 1
- GW13 H v Manchester United 88' Luke Shaw: no structured culprit — reports only
- GW14 H v Sunderland 45' Trai Hume [pen]: Amar Dedić conceded the penalty [CONFIRMED — SofaScore]

### xG by situation (E5, Understat, 8 matches: GW1, 2, 3, 4, 5, 6, 7, 8)
| Situation | Shots for | xG for | Goals for | Shots against | xG against | Goals against |
|---|---|---|---|---|---|---|
| open play | 76 | 7.89 | 10 | 100 | 9.63 | 10 |
| corner | 7 | 0.75 | 1 | 23 | 2.20 | 0 |
| set piece | 12 | 0.56 | 1 | 9 | 1.79 | 0 |
| direct FK | 2 | 0.09 | 0 | 4 | 0.21 | 0 |
| penalty | 1 | 0.76 | 0 | 2 | 1.52 | 2 |
Totals per match: xG 1.26 (npxG 1.16) for, xGA 1.92 (np 1.73) against · dead-ball share of xG 22% for, 37% against · penalties won 1, conceded 2 (E9; includes missed).

**Corner shot zones (E6, Understat; lane from the attacking team's view, side of delivery not published):** for — 7 shots, xG 0.75, 1 goals, headed 4: 6-yard box, central 2 shots, xG 0.62, 1 goals; penalty area, central 2 shots, xG 0.06, 0 goals; outside box, left 1 shots, xG 0.03, 0 goals · against — 23 shots conceded, xG 2.20, 0 goals, headed 8: 6-yard box, central 4 shots, xG 1.66, 0 goals; penalty area, central 4 shots, xG 0.19, 0 goals; outside box, left 5 shots, xG 0.10, 0 goals. Delivery type (in/out-swinging) and first-contact winner are video items — see the narrative Set pieces block.

**Set-piece defending (F10, 8 league matches):** corners faced 44 · corner shots conceded 23 (headed 8), xG 2.20, goals 0 · xG per corner faced 0.050 (rank 12 of 20, 1 = weakest) · weak zone: six-yard box (1.69 xG, 77% of theirs v 65% league) · signal: **neutral** [DERIVED] · scheme: not recorded  (claude/set-piece-takers.md)

**Corners (E10 data layer):** observed takers GW1–15 [CONFIRMED — LiveScore Block L, 43 corners; side L/R as LiveScore records it; foot from SofaScore]: Lewis Hall 23 (2L/21R, 6 short, left foot); Jacob Murphy 8 (7L/1R, 1 short, right foot); Harvey Barnes 7 (7L/0R, right foot); Anthony Elanga 3 (3L/0R, right foot). First contact on corners that ended in a shot (Understat) — for: Yoane Wissa 3 (2 headed) — 1 goal, Lewis Hall 2, Nick Woltemade 1 (1 headed), Joelinton 1 (1 headed) · against (who beat them): Alexander Isak 2 (2 headed), Joe Gelhardt 2, Darío Osorio 2, Jan Paul van Hecke 1 (1 headed), Semi Ajayi 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 40.2 (rank 12 of 20, 1 = highest line) · block length 21.6 (rank 11, 1 = most compact) · width 61.4. Per match: GW10 A v Fulham 4-2-3-1: back line 38, front 58, length 19, width 64 (42% poss); GW11 H v Arsenal 4-2-3-1: back line 36, front 55, length 19, width 59 (34% poss); GW12 A v Brighton & Hove Albion 4-2-3-1: back line 39, front 64, length 24, width 59 (35% poss); GW13 H v Manchester United 4-2-3-1: back line 45, front 63, length 18, width 56 (40% poss); GW14 H v Sunderland 4-2-3-1: back line 52, front 72, length 20, width 56 (69% poss); GW15 A v Ipswich Town 4-2-3-1: back line 40, front 68, length 28, width 69 (51% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 2 league match(es) v LB-coded sides — xG 1.21/match and 1.5 pts/match v 1.25 and 1.5 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW14 H v Sunderland 0–1, xG 1.28, box shots 12, poss 69%; GW15 A v Ipswich Town 3–0, xG 1.13, box shots 8, poss 51%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Elanga 2, Hall 1, Woltemade 1** · FPL editorial order: Hall #1, Elanga #2, J.Murphy #3
- Direct free-kick shooters: **Osula 1, Dedic 1** · FPL order: Hall #1, Schär #2, Dedić #3
- Penalties taken: **Wissa 1** · FPL order: Barnes #1, Wissa #2, Osula #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Hall 3, Thiaw 2, Schär 2**
- Corner targets (headed shots from corners): **Wissa 2, Woltemade 1, Joelinton 1** · corner shots 7
- **DISAGREEMENT:** observed corner taker Anthony Elanga (2) v FPL #1 Hall — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Jacob Ramsey 3 (0.59/90, percentile 94, 459 min); Jacob Murphy 4 (0.58/90, percentile 93, 623 min); Tino Livramento 1 (0.49/90, percentile 90, 185 min); Nico González 3 (0.39/90, percentile 85, 687 min); Harvey Barnes 4 (0.27/90, percentile 75, 1322 min); William Osula 2 (0.27/90, percentile 75, 671 min) · club total 29 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 365 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 9.61, field tilt 29.5, possession 40%, box entries 7, direct speed 3.26, SCA 24; GW2: PPDA 19.63, field tilt 34.2, possession 42.5%, box entries 10, direct speed 2.17, SCA 22; GW3: PPDA 6.53, field tilt 50.6, possession 57.2%, box entries 8, direct speed 2.41, SCA 16; GW4: PPDA 9.94, field tilt 53.2, possession 49.4%, box entries 7, direct speed 1.63, SCA 14; GW5: PPDA 11.67, field tilt 45.9, possession 55.5%, box entries 6, direct speed 2.01, SCA 20; GW6: PPDA 6.65, field tilt 63.3, possession 66.7%, box entries 22, direct speed 2.3, SCA 38; GW7: PPDA 7.44, field tilt 58.9, possession 50.2%, box entries 12, direct speed 2.49, SCA 30; GW8: PPDA 9.16, field tilt 47.8, possession 46.9%, box entries 9, direct speed 3.34, SCA 17; GW9: PPDA 13.81, field tilt 49.4, possession 51.6%, box entries 12, direct speed 2.15, SCA 34; GW10: PPDA 11.53, field tilt 34.5, possession 42.3%, box entries 12, direct speed 2.04, SCA 16; GW11: PPDA 11.56, field tilt 33.2, possession 34.2%, box entries 8, direct speed 3.14, SCA 20; GW12: PPDA 11.12, field tilt 29, possession 35.7%, box entries 10, direct speed 3.44, SCA 9; GW13: PPDA 7.8, field tilt 47.6, possession 40.6%, box entries 8, direct speed 2.99, SCA 22; GW14: PPDA 6.33, field tilt 77.1, possession 68.9%, box entries 16, direct speed 2.22, SCA 39

**Zone 14 (C13, SofaScore heat-map points, 15 league matches):** for 23.7/match (rank 15 of 20) · conceded 27.8/match (rank 12 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 6.4/match · allowed 6.1/match · PPDA 9.6. Per match for/allowed: GW3 8/3; GW4 5/9; GW5 4/7; GW6 7/1; GW7 11/8; GW8 5/10 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Lukáš Horníček (16, 3/3)
- DEF: Lewis Hall (16, 3/3), Malick Thiaw (14, 3/3), Dan Burn (14, 3/3), Lewis Miley (13, 3/3)
- MID: Harvey Barnes (16, 3/3), Jacob Ramsey (10, 3/3), Nico González (8, 1/3), Joelinton (6, 1/3), Yoane Wissa (3, 0/3)
- FWD: William Osula (11, 2/3)
- Contested slots: M Yoane Wissa 3 v Sean Steur 2 · Excluded (FPL flag): Joe Willock — Illness - 75% chance of playing; Jacob Murphy — Has joined FC Kaiserslautern on loan for the rest of the season
- Absent last match (E12, SofaScore list): Dedić (ban (cards)), Livramento (ban (cards)), Jaouen (Hamstring Injury), Willock (Illness; doubtful)
- Substitutions this season (C3): GW13 66' Joe Willock→Jacob Murphy TACTICAL; GW13 65' Jacob Ramsey→Nico González CARD-RISK; GW14 80' Anthony Elanga→Jacob Murphy CHASING; GW14 80' William Osula→Matías Fernández-Pardo CHASING; GW14 80' Jacob Ramsey→Nico González CHASING; GW14 63' Joe Willock→Joelinton CHASING; GW14 22' Tino Livramento→Amar Dedić INJURY [CONFIRMED: SofaScore flag + LiveScore 'injury']; GW15 88' Jacob Ramsey→Yoane Wissa LATE; GW15 88' Dan Burn→Sven Botman CARD-RISK; GW15 76' Matías Fernández-Pardo→William Osula GAME-STATE; GW15 76' Harvey Barnes→Bazoumana Touré GAME-STATE; GW15 61' Joelinton→Aladji Bamba GAME-STATE

### First-choice players and absences (F14) — generated 2026-12-15 07:41 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Lukáš Horníček | start weight 16 | OK | a | — | — |
| CB | Malick Thiaw | start weight 14 | OK | a | Fabian Schär | — |
| CB | Dan Burn | start weight 14 | OK | a 100% | Fabian Schär | — |
| xGI #1 | Harvey Barnes | xGI 6.47 | OK | a | Joe Willock | — |
| xGI #2 | Yoane Wissa | xGI 3.67 | OK | a | Joe Willock | — |
| Penalties #1 (FPL) | Barnes | FPL order | OK | a | Wissa | — |
| Direct FK #1 (FPL) | Hall | FPL order | OK | a 100% | Schär | — |
| Corners (observed) | Lewis Hall | 23 corners taken | OK | a 100% | Jacob Murphy | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 H Liverpool FC: Dan Burn (Lack of Fitness) · GW2 A Tottenham Hotspur: Dan Burn (Ankle Injury) · GW3 H Bournemouth: Dan Burn (Ankle Injury) · GW4 A Leeds United: Dan Burn (Ankle Injury) · GW5 H Hull City: Dan Burn (Ankle Injury) · GW6 A Coventry City: Dan Burn (did not start) · GW7 H Aston Villa: Dan Burn (did not start) · GW8 A Crystal Palace: Malick Thiaw (did not start), Yoane Wissa (did not start) · GW9 H Everton: Malick Thiaw (did not start), Yoane Wissa (did not start) · GW10 A Fulham: all started · GW11 H Arsenal: Yoane Wissa (did not start) · GW12 A Brighton & Hove Albion: Yoane Wissa (did not start) · GW13 H Manchester United: Yoane Wissa (did not start) · GW14 H Sunderland: Yoane Wissa (did not start) · GW15 A Ipswich Town: Yoane Wissa (did not start)

### Next fixtures (all competitions)
- Sat 19 Dec 12:30 UTC · Premier League R16 · A v Brentford
- Sat 26 Dec 20:00 UTC · Premier League R17 · H v Manchester City
- Wed 30 Dec 19:30 UTC · Premier League R18 · H v Nottingham Forest
- Sun 03 Jan 14:00 UTC · Premier League R19 · A v Chelsea
- Thu 07 Jan 20:00 UTC · Premier League R20 · A v Manchester United
- Mon 11 Jan 19:30 UTC · FA Cup R3 · A v Blackburn Rovers

### FPL availability flags (players with league minutes this season)
Livramento — Hamstring injury - Unknown return date (0%); Elanga — Illness - 75% chance of playing (75%); Willock — Illness - 75% chance of playing (75%); Woltemade — Has joined Juventus on loan for the rest of the season (0%)
<!-- AUTO:END -->
### Match-log facts (FX-09, one line per league match)
- GW1 H Liverpool FC 2–2 · xG 1.58–2.98 · poss 39% · 4-2-3-1 · scorers: Anthony Elanga 5', Joe Willock 57'
- GW2 A Tottenham Hotspur 2–0 · xG 0.72–1.12 · poss 42% · 4-2-3-1 · scorers: Anthony Elanga 62', Yoane Wissa 72'
- GW3 H Bournemouth 2–2 · xG 0.71–1.37 · poss 58% · 4-2-3-1 · scorers: Harvey Barnes 37', Jacob Ramsey 88'
- GW4 A Leeds United 1–4 · xG 0.88–2.08 · poss 50% · 4-2-3-1 · scorers: Bazoumana Touré 90'
- GW5 H Hull City 2–1 · xG 1.44–1.59 · poss 56% · 4-2-3-1 · scorers: Joe Willock 3', Lewis Hall 7'
- GW6 A Coventry City 1–4 · xG 1.84–1.47 · poss 67% · 4-2-3-1 · scorers: Sven Botman 70'
- GW7 H Aston Villa 0–1 · xG 0.99–1.57 · poss 50% · 4-2-3-1 · scorers: none
- GW8 A Crystal Palace 2–0 · xG 0.95–1.59 · poss 47% · 4-2-3-1 · scorers: William Osula 47', Harvey Barnes 58'
- GW9 H Everton 0–1 · xG 1.29–2.34 · poss 52% · 4-2-3-1 · scorers: none
- GW10 A Fulham 1–1 · xG 1.14–0.70 · poss 42% · 4-2-3-1 · scorers: Jacob Murphy 80'
- GW11 H Arsenal 2–2 · xG 1.71–1.49 · poss 34% · 4-2-3-1 · scorers: Harvey Barnes 49', Malick Thiaw 62'
- GW12 A Brighton & Hove Albion 1–0 · xG 1–1.73 · poss 35% · 4-2-3-1 · scorers: Harvey Barnes 8'
- GW13 H Manchester United 2–1 · xG 1.97–1.40 · poss 40% · 4-2-3-1 · scorers: Harvey Barnes 30', Harvey Barnes 85'
- GW14 H Sunderland 0–1 · xG 1.28–1.02 · poss 69% · 4-2-3-1 · scorers: none
- GW15 A Ipswich Town 3–0 · xG 1.13–0.78 · poss 51% · 4-2-3-1 · scorers: Matías Fernández-Pardo 1', Matías Fernández-Pardo 7', Dara O'Shea 9'
### Corner takers observed (LiveScore Block L)
- Lewis Hall: 23 corners (2 left, 21 right, 6 short)
- Jacob Murphy: 8 corners (7 left, 1 right, 1 short)
- Harvey Barnes: 7 corners (7 left, 0 right)
- Anthony Elanga: 3 corners (3 left, 0 right)
- Matias Fernandez-Pardo: 2 corners (2 left, 0 right, 1 short)
