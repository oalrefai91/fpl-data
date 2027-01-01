# Newcastle United — data doc
*Feeder-written (2026-12-31 23:18 UTC); do not edit. Narrative: `profiles/teams/newcastle.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-31 23:18 UTC)
**Manager:** Matthias Jaissle · **Venue:** St James' Park · **SofaScore:** https://www.sofascore.com/football/team/newcastle-united/39 · **FPL code:** NEW
**Table:** 9th, 26 pts (7W 5D 6L, GF 28 GA 25) · Home 16th (2-4-4, 13:15) · Away 3rd (5-1-2, 15:10)
**Standing context (F15):** 20 league games left · points v 4th -7, v 5th -4, v 17th (last safe) +10, v 18th +13 · goal difference +3
**Suspension watch (D7, all players of the club):** N.Gonzalez — 🟨 **ONE FROM A BAN** (4/5 before GW19); Schär — 🟨 2 from a ban (3/5); Burn — ⛔ SUSPENDED (Suspended until 16 Jan); J.Ramsey — 🟨 **ONE FROM A BAN** (4/5 before GW19); J.Murphy — 🟨 2 from a ban (3/5); Joelinton — 🟨 **ONE FROM A BAN** (4/5 before GW19); L.Miley — 🟨 2 from a ban (3/5); Wissa — ⚠ 5/5 yellows — at the threshold, check the ban was served [FPL]
**Goal timing & game state (F17, 18 league matches):** goals after 75′ — for 4/28 (14%), against 6/25 (24%) · scored first 9, conceded first 9 (50% of matches), goalless 0 · points from losing positions 5 of 27 (9 matches behind at some point) · points from winning positions 25 of 33 (11 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Hall (DEF) 8.9/90, hit 10/18; Burn (DEF) 12.3/90, hit 7/13; Thiaw (DEF) 8.7/90, hit 6/17; Botman (DEF) 11.8/90, hit 5/11; N.Gonzalez (MID) 11.5/90, hit 5/14; L.Miley (MID) 11.1/90, hit 5/16
**Manager tenure (F13, SofaScore):** Matthias Jaissle since 05 Aug 2026 · 21 matches in charge, all competitions (9W 5D 7L) · 18 league matches this season · contract to 30 Jun 2030 · previous club Al-Ahli · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Sunderland — last 4: Dec 2026 Premier League Newcastle United 0–1 Sunderland (yellows 3–3, reds 1–0, xG 1.28–1.02); Mar 2026 Premier League Newcastle United 1–2 Sunderland (yellows 1–6, xG 1.29–2.36); Dec 2025 Premier League Sunderland 1–0 Newcastle United (yellows 5–4, xG 0.30–0.24); Jan 2024 FA Cup Sunderland 0–3 Newcastle United (yellows 4–2, no xG) · 28 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 52.8%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 0.7/match (line height), fast breaks 1.3/match (season), both sides' xG 2.91/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 10 (permanent 9, loan 0, free 0, loan returns 1) · out 13 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 18 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 22.72 | 16 | Big chances against | 41 | 7 |
| xGOT | 23.24 | 12 | Box shots against | 182 | 16 |
| xA | 14.69 | 14 | Corners against | 82 | 10 |
| Shots | 227 | 14 | Crosses faced | 320 | 12 |
| SoT | 73 | 13 | Dribbled past | 137 | 14 |
| Big chances | 45 | 13 | Errors→shot | 17 | 15 |
| Shots in box | 141 | 15 | GK goals prevented | 4.81 | 2 |
| Corners | 102 | 5 | Clearances | 567 | 3 |
| Crosses | 333 | 8 | Tackles | 270 | 13 |
| Fast breaks | 24 | 9 | Interceptions | 143 | 16 |
| FK shots | 7 | 8 | Def. contributions | 1070 | 4 |
| Possession % | 49.39 | 12 | Aerial % | 53.35 | 3 |
| Pass % | 79.10 | 15 | Duel % | 49.52 | 13 |
| Long balls | 644 | 6 | Fouls | 222 | 15 |
| Dribbles | 107 | 15 | Yellows | 47 | 19 |
| Shots against | 285 | 16 | Km covered | 2099 | 7 |
| SoT against | 90 | 14 | Sprints | 2177 | 3 |
Per match: xG 1.26 · xGOT 1.29 · shots 12.6 · shots against 15.8 · big chances 2.5 for / 2.3 against · corners 5.7 / 4.6 · crosses 18.5 / 17.8 · possession 49.4%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 13 | H | Manchester United | 2–1 | 1.97/— | 1.40/— | 40 | 12/13 | 5/3 | 11/8 | 2/4 | 4/2 | 4/3 | 18/3 v 10/1 | 0/3 |
| 14 | H | Sunderland | 0–1 | 1.28/— | 1.02/— | 69 | 20/5 | 4/3 | 12/2 | 8/0 | 3/1 | 16/0 | 48/7 v 8/2 | 0/2 |
| 15 | A | Ipswich Town | 3–0 | 1.13/— | 0.78/— | 51 | 12/13 | 3/2 | 8/9 | 3/2 | 2/0 | 4/5 | 23/4 v 16/6 | 1/4 |
| 16 | A | Brentford | 4–1 | 1.63/— | 1.53/— | 57 | 19/16 | 10/3 | 11/12 | 6/8 | 4/3 | 8/3 | 19/5 v 18/2 | 0/4 |
| 17 | H | Manchester City | 1–2 | 0.97/— | 2.16/— | 50 | 12/12 | 5/6 | 10/11 | 2/4 | 3/3 | 6/4 | 21/6 v 6/2 | 0/5 |
| 18 | H | Nottingham Forest | 2–2 | 1.49/— | 2.13/— | 50 | 12/22 | 7/10 | 8/18 | 3/8 | 6/4 | 10/9 | 19/2 v 36/5 | 3/2 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 13 | H | Manchester United | 2–1 | 4-2-3-1 | 15/11 | 3/3 | 0/0 | 336/516 | 67/48 | Jaouen (Hamstring Injury), Joelinton (Knock Injury), Fernández-Pardo (Knock Injury), Steur (Illness; doubtful) | Maguire (ban (yellows)), Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury), Mazraoui (Illness; doubtful) | Darren England |
| 14 | H | Sunderland | 0–1 | 4-2-3-1 | 13/16 | 3/3 | 1/0 | 496/232 | 72/37 | Jaouen (Hamstring Injury), Steur (Illness; doubtful) | Meunier (ban (red)), Brobbey (Physical Discomfort), Ballard (Hamstring Injury), Fée (Physical Discomfort), Xhaka (Muscle Injury), Diarra (Muscle Injury), Mundle (Knee Injury), Alderete (Illness; doubtful) | Paul Tierney |
| 15 | A | Ipswich Town | 3–0 | 4-2-3-1 | 11/12 | 2/4 | 0/0 | 429/421 | 64/47 | Dedić (ban (cards)), Livramento (ban (cards)), Jaouen (Hamstring Injury), Willock (Illness; doubtful) | Furlong (Knee Injury), Palacios (Hamstring Injury) | Peter Bankes |
| 16 | A | Brentford | 4–1 | 4-2-3-1 | 7/8 | 4/0 | 0/1 | 456/341 | 65/48 | Jaouen (Hamstring Injury), Livramento (Hamstring Injury), Dedić (Hamstring Injury; doubtful) | Hickey (Hamstring Injury), Wilson (Foot Injury), Schuster (Ankle Injury), Furo (Lack of Fitness), Collins (Knee Injury), Henry (Muscle Injury) | Thomas Bramall |
| 17 | H | Manchester City | 1–2 | 4-1-4-1 | 14/15 | 0/1 | 0/0 | 441/448 | 42/58 | Wissa (ban (yellows)), Jaouen (Hamstring Injury), Livramento (Hamstring Injury) | Kovačić (Muscle Injury) | Stuart Attwell |
| 18 | H | Nottingham Forest | 2–2 | 4-2-3-1 | 9/8 | 2/2 | 1/0 | 390/367 | 68/72 | Jaouen (Hamstring Injury), Livramento (Hamstring Injury) | Savona (Knee Injury), Muñoz (Knock Injury; doubtful) | Simon Hooper |
Per match: fouls 12.3 / 11.2 · yellows 2.72 / 2.22 · reds 3 / 1 (season) · offsides forced 1.4, committed 2.7 · crosses attempted 18.5 / faced 17.8. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (10): xG 1.34 for / 1.81 against per match · Away (8): xG 1.16 / 1.38. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW18 H v Nottingham Forest 2–2 (Wed 30 Dec 19:30 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Lukáš Horníček | G | 90 | 8 | 0.00 | 0.00 | 0 | 0 | 4 | 0 | 42 |
| Lewis Miley | D | 90 | 6.3 | 0.00 | 0.01 | 0 | 0 | 3 | 1 | 59 |
| Malick Thiaw | D | 90 | 7.8 | 0.00 | 0.16 | 2 | 0 | 13 | 0 | 65 |
| Dan Burn | D | 90 | 7.6 | 0.00 | 0.00 | 0 | 0 | 19 | 0 | 61 |
| Lewis Hall | D | 90 | 7.4 | 0.10 | 0.05 | 0 | 2 | 12 | 7 | 95 |
| Jacob Ramsey | M | 62 | 6.5 | 0.31 | 0.04 | 0 | 2 | 3 | 0 | 37 |
| Nico González | M | 90 | 7.2 | 0.04 | 0.04 | 0 | 1 | 14 | 0 | 61 |
| Jacob Murphy | M | 62 | 6.3 | 0.23 | 0.03 | 1 | 1 | 3 | 4 | 39 |
| Joe Willock | M | 62 | 6.7 | 0.09 | 0.25 | 3 | 2 | 1 | 1 | 26 |
| Harvey Barnes | M | 89 | 7.4 | 0.74 | 0.08 | 2 | 3 | 2 | 2 | 43 |
| Matías Fernández-Pardo | F | 81 | 8 | 0.05 | 0.44 | 1 | 1 | 2 | 1 | 33 |
Subs used: Joelinton (28'), Aladji Bamba (28'), Anthony Elanga (28'), William Osula (9'), Sven Botman (1')
Goals: 10' Harvey Barnes [own]; 20' Harvey Barnes (assist Malick Thiaw) [own]; 49' Liam Delap [opp]; 62' Morgan Gibbs-White [opp]
Substitutions (own): 62' Aladji Bamba for Jacob Ramsey; 62' Joelinton for Joe Willock; 62' Anthony Elanga for Jacob Murphy; 81' William Osula for Matías Fernández-Pardo; 90' Sven Botman for Harvey Barnes
Cards: 23' Liam Delap (yellow, opp); 39' Malick Thiaw (yellow, own); 72' Nikola Milenković (yellow, opp); 90' Joelinton (yellow, own); 90' Dan Burn (red, own)
**Baseline XI change vs GW17 (4-1-4-1 → 4-2-3-1):** in — Joe Willock; out — Joelinton.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 13 | H Manchester United | 30' | FOR | Harvey Barnes | Malick Thiaw | [no Understat] | — |
| 13 | H Manchester United | 85' | FOR | Harvey Barnes | Anthony Elanga | [no Understat] | — |
| 13 | H Manchester United | 88' | AGAINST | Luke Shaw | Bryan Mbeumo | [no Understat] | — |
| 14 | H Sunderland | 45' | AGAINST | Trai Hume | — | penalty | — |
| 15 | A Ipswich Town | 1' | FOR | Matías Fernández-Pardo | Jacob Murphy | [no Understat] | — |
| 15 | A Ipswich Town | 7' | FOR | Matías Fernández-Pardo | Jacob Murphy | [no Understat] | — |
| 15 | A Ipswich Town | 9' | FOR | Dara O'Shea | — | own goal | — |
| 16 | A Brentford | 4' | AGAINST | Dango Ouattara | Igor Thiago | [no Understat] | — |
| 16 | A Brentford | 34' | FOR | Harvey Barnes | Lewis Hall | [no Understat] | — |
| 16 | A Brentford | 47' | FOR | Joelinton | Harvey Barnes | [no Understat] | — |
| 16 | A Brentford | 51' | FOR | Harvey Barnes | Jacob Ramsey | [no Understat] | — |
| 16 | A Brentford | 57' | FOR | Matías Fernández-Pardo | Jacob Murphy | [no Understat] | — |
| 17 | H Manchester City | 17' | AGAINST | Erling Haaland | Joško Gvardiol | [no Understat] | — |
| 17 | H Manchester City | 41' | FOR | Jacob Murphy | — | [no Understat] | — |
| 17 | H Manchester City | 44' | AGAINST | Jérémy Doku | Erling Haaland | [no Understat] | — |
| 18 | H Nottingham Forest | 10' | FOR | Harvey Barnes | — | [no Understat] | — |
| 18 | H Nottingham Forest | 20' | FOR | Harvey Barnes | Malick Thiaw | [no Understat] | — |
| 18 | H Nottingham Forest | 49' | AGAINST | Liam Delap | — | [no Understat] | — |
| 18 | H Nottingham Forest | 62' | AGAINST | Morgan Gibbs-White | — | [no Understat] | — |
Scored 28: [no Understat] 14, open play 10, corner 1, set piece 1, penalty 1, own goal 1 · Conceded 25: open play 10, [no Understat] 10, penalty 3, own goal 2. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW16 AG v Brentford 4' Dango Ouattara (assist Igor Thiago.Goal confirmed): — no commentary line — · before: 2' Attempt blocked. Jacob Murphy (Newcastle United) left footed shot from the left side of the  ‹ 1' Corner, Newcastle United. Conceded by Vitaly Janelt. ‹  First Half begins.
- GW16 FOR v Brentford 34' Harvey Barnes: — no commentary line — · before: 33' Substitution, Brentford. Hákon Valdimarsson replaces Mikkel Damsgaard. ‹ 31' Joelinton (Newcastle United) wins a free kick in the attacking half. ‹ 31' Foul by Caoimhín Kelleher (Brentford).
- GW16 FOR v Brentford 47' Joelinton (assist Harvey Barnes): — no commentary line — · before: 47' Jacob Ramsey (Newcastle United) is shown the yellow card for excessive celebration. ‹ 45' Second Half begins Brentford 1, Newcastle United 1. ‹ 45+6' First Half ends, Brentford 1, Newcastle United 1.
- GW16 FOR v Brentford 51' Harvey Barnes (assist Jacob Ramsey): — no commentary line — · before: 49' Attempt blocked. Keane Lewis-Potter (Brentford) right footed shot from the left side of the ‹ 47' Goal! Brentford 1, Newcastle United 2. Joelinton (Newcastle United) header from the left si ‹ 47' Jacob Ramsey (Newcastle United) is shown the yellow card for excessive celebration.
- GW16 FOR v Brentford 57' Matias Fernandez-Pardo (assist Jacob Murphy): — no commentary line — · before: 56' Corner, Brentford. Conceded by Joelinton. ‹ 54' Delay over. They are ready to continue. ‹ 52' Attempt blocked. Dango Ouattara (Brentford) left footed shot from the right side of the box
- GW17 AG v Manchester City 17' Erling Haaland (assist Josko Gvardiol): — no commentary line — · before: 16' Offside, Newcastle United. Dan Burn is caught offside. ‹ 15' Harvey Barnes (Newcastle United) wins a free kick in the attacking half. ‹ 15' Foul by Ayyoub Bouaddi (Manchester City).
- GW17 FOR v Manchester City 41' Jacob Murphy: — no commentary line — · before: 36' Offside, Newcastle United. Malick Thiaw is caught offside. ‹ 35' Corner, Newcastle United. Conceded by Ayyoub Bouaddi. ‹ 34' Attempt saved. Antoine Semenyo (Manchester City) left footed shot from the centre of the bo
- GW17 AG v Manchester City 44' Jérémy Doku (assist Erling Haaland): — no commentary line — · before: 41' Dan Burn (Newcastle United) wins a free kick in the defensive half. ‹ 41' Foul by Elliot Anderson (Manchester City). ‹ 41' Goal! Newcastle United 1, Manchester City 1. Jacob Murphy (Newcastle United) right footed s
- GW18 FOR v Nottingham Forest 10' Harvey Barnes: — no commentary line — · before: 9' Offside, Newcastle United. Jacob Murphy is caught offside. ‹ 8' Attempt saved. Murillo (Nottingham Forest) left footed shot from the centre of the box is sa ‹ 8' Attempt saved. Morgan Gibbs-White (Nottingham Forest) right footed shot from outside the box
- GW18 FOR v Nottingham Forest 20' Harvey Barnes (assist Malick Thiaw): — no commentary line — · before: 19' Foul by Malick Thiaw (Newcastle United). ‹ 19' Igor Jesus (Nottingham Forest) wins a free kick on the left wing. ‹ 17' Delay over. They are ready to continue.
- GW18 AG v Nottingham Forest 49' Liam Delap: — no commentary line — · before: 48' Attempt saved. Liam Delap (Nottingham Forest) left footed shot from the centre of the box i ‹ 48' Corner, Nottingham Forest. Conceded by Lukás Hornícek. ‹ 47' Attempt blocked. Morgan Gibbs-White (Nottingham Forest) right footed shot from the centre o
- GW18 AG v Nottingham Forest 62' Morgan Gibbs-White: — no commentary line — · before: 61' Attempt blocked. Harvey Barnes (Newcastle United) right footed shot from the centre of the  ‹ 59' Attempt saved. Luca Netz (Nottingham Forest) right footed shot from outside the box is save ‹ 59' Delay in match because of an injury Jair Cunha (Nottingham Forest).

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW13 H v Manchester United 88' Luke Shaw: no structured culprit — reports only
- GW14 H v Sunderland 45' Trai Hume [pen]: Amar Dedić conceded the penalty [CONFIRMED — SofaScore]
- GW16 A v Brentford 4' Dango Ouattara: no structured culprit — reports only
- GW17 H v Manchester City 17' Erling Haaland: Dan Burn [DERIVED — LiveScore: 'fside, Newcastle United. Dan Burn is caught offside.']
- GW17 H v Manchester City 44' Jérémy Doku: Malick Thiaw [DERIVED — LiveScore: 'fside, Newcastle United. Malick Thiaw is caught offside.']
  · GW17 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Dan Burn [CONFIRMED — SofaScore error flag]
  · GW17 other flags: Dan Burn clearanceOffLine 1; Fabian Schär errorLeadToAShot 1; Lewis Hall lastManTackle 1
- GW18 H v Nottingham Forest 49' Liam Delap: no structured culprit — reports only
- GW18 H v Nottingham Forest 62' Morgan Gibbs-White: no structured culprit — reports only
  · GW18 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Dan Burn [CONFIRMED — SofaScore error flag]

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

**Corners (E10 data layer):** observed takers GW1–18 [CONFIRMED — LiveScore Block L, 43 corners; side L/R as LiveScore records it; foot from SofaScore]: Lewis Hall 23 (2L/21R, 6 short, left foot); Jacob Murphy 8 (7L/1R, 1 short, right foot); Harvey Barnes 7 (7L/0R, right foot); Anthony Elanga 3 (3L/0R, right foot). First contact on corners that ended in a shot (Understat) — for: Yoane Wissa 3 (2 headed) — 1 goal, Lewis Hall 2, Nick Woltemade 1 (1 headed), Joelinton 1 (1 headed) · against (who beat them): Alexander Isak 2 (2 headed), Joe Gelhardt 2, Darío Osorio 2, Jan Paul van Hecke 1 (1 headed), Semi Ajayi 1 (1 headed). Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 40.8 (rank 10 of 20, 1 = highest line) · block length 21.5 (rank 12, 1 = most compact) · width 60.3. Per match: GW13 H v Manchester United 4-2-3-1: back line 45, front 63, length 18, width 56 (40% poss); GW14 H v Sunderland 4-2-3-1: back line 52, front 72, length 20, width 56 (69% poss); GW15 A v Ipswich Town 4-2-3-1: back line 40, front 68, length 28, width 69 (51% poss); GW16 A v Brentford 4-2-3-1: back line 44, front 64, length 20, width 53 (57% poss); GW17 H v Manchester City 4-1-4-1: back line 46, front 67, length 21, width 52 (50% poss); GW18 H v Nottingham Forest 4-2-3-1: back line 41, front 63, length 22, width 61 (50% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 3 league match(es) v LB-coded sides — xG 1.30/match and 1.3 pts/match v 1.25 and 1.5 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW14 H v Sunderland 0–1, xG 1.28, box shots 12, poss 69%; GW15 A v Ipswich Town 3–0, xG 1.13, box shots 8, poss 51%; GW18 H v Nottingham Forest 2–2, xG 1.49, box shots 8, poss 50%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Elanga 2, Hall 1, Woltemade 1** · FPL editorial order: Hall #1, Elanga #2, J.Murphy #3
- Direct free-kick shooters: **Osula 1, Dedic 1** · FPL order: Hall #1, Schär #2, Barnes #3
- Penalties taken: **Wissa 1** · FPL order: Barnes #1, Wissa #2, Osula #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Hall 3, Thiaw 2, Schär 2**
- Corner targets (headed shots from corners): **Wissa 2, Woltemade 1, Joelinton 1** · corner shots 7
- **DISAGREEMENT:** observed corner taker Anthony Elanga (2) v FPL #1 Hall — verify before crediting set-piece pairings

**Through-ball suppliers (Block P, PL/Opta, season):** Jacob Murphy 5 (0.54/90, percentile 92, 841 min); Tino Livramento 1 (0.49/90, percentile 90, 185 min); Jacob Ramsey 3 (0.39/90, percentile 86, 701 min); Nico González 3 (0.29/90, percentile 81, 926 min); William Osula 2 (0.26/90, percentile 78, 685 min) · club total 31 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 380 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 9.61, field tilt 29.5, possession 40%, box entries 7, direct speed 3.26, SCA 24; GW2: PPDA 19.63, field tilt 34.2, possession 42.5%, box entries 10, direct speed 2.17, SCA 22; GW3: PPDA 6.53, field tilt 50.6, possession 57.2%, box entries 8, direct speed 2.41, SCA 16; GW4: PPDA 9.94, field tilt 53.2, possession 49.4%, box entries 7, direct speed 1.63, SCA 14; GW5: PPDA 11.67, field tilt 45.9, possession 55.5%, box entries 6, direct speed 2.01, SCA 20; GW6: PPDA 6.65, field tilt 63.3, possession 66.7%, box entries 22, direct speed 2.3, SCA 38; GW7: PPDA 7.44, field tilt 58.9, possession 50.2%, box entries 12, direct speed 2.49, SCA 30; GW8: PPDA 9.16, field tilt 47.8, possession 46.9%, box entries 9, direct speed 3.34, SCA 17; GW9: PPDA 13.81, field tilt 49.4, possession 51.6%, box entries 12, direct speed 2.15, SCA 34; GW10: PPDA 11.53, field tilt 34.5, possession 42.3%, box entries 12, direct speed 2.04, SCA 16; GW11: PPDA 11.56, field tilt 33.2, possession 34.2%, box entries 8, direct speed 3.14, SCA 20; GW12: PPDA 11.12, field tilt 29, possession 35.7%, box entries 10, direct speed 3.44, SCA 9; GW13: PPDA 7.8, field tilt 47.6, possession 40.6%, box entries 8, direct speed 2.99, SCA 22; GW14: PPDA 6.33, field tilt 77.1, possession 68.9%, box entries 16, direct speed 2.22, SCA 39; GW15: PPDA 8.86, field tilt 54.6, possession 51%, box entries 19, direct speed 2.73, SCA 24; GW16: PPDA 8.48, field tilt 58.9, possession 56.3%, box entries 16, direct speed 3.1, SCA 37; GW17: PPDA 7.83, field tilt 53.4, possession 50.5%, box entries 13, direct speed 1.88, SCA 20; GW18: PPDA 10.12, field tilt 49.9, possession 50.4%, box entries 16, direct speed 2.73, SCA 22

**Zone 14 (C13, SofaScore heat-map points, 18 league matches):** for 24.9/match (rank 15 of 20) · conceded 29.4/match (rank 10 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 6.4/match · allowed 6.1/match · PPDA 9.6. Per match for/allowed: GW3 8/3; GW4 5/9; GW5 4/7; GW6 7/1; GW7 11/8; GW8 5/10 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Lukáš Horníček (16, 3/3)
- DEF: Lewis Hall (16, 3/3), Malick Thiaw (15, 3/3), Amar Dedić (4, 0/3), Fabian Schär (1, 0/3)
- MID: Harvey Barnes (16, 3/3), Lewis Miley (14, 3/3), Jacob Ramsey (13, 3/3), Nico González (12, 3/3), Joelinton (8, 2/3)
- FWD: Matías Fernández-Pardo (10, 3/3)
- Contested slots: M Joelinton 8 v Joe Willock 8 · Excluded (FPL flag): Dan Burn — Suspended until 16 Jan; Tino Livramento — Hamstring injury - Unknown return date; Jacob Murphy — Has joined FC Kaiserslautern on loan for the rest of the season
- Absent last match (E12, SofaScore list): Jaouen (Hamstring Injury), Livramento (Hamstring Injury)
- Substitutions this season (C3): GW16 59' Joelinton→Joe Willock CARD-RISK; GW16 59' Dan Burn→Sven Botman INJURY [CONFIRMED: SofaScore flag + LiveScore 'injury']; GW17 85' Harvey Barnes→William Osula LATE; GW17 73' Joelinton→Joe Willock CHASING; GW17 73' Nico González→Amar Dedić CHASING; GW17 73' Jacob Murphy→Anthony Elanga CHASING; GW17 72' Malick Thiaw→Fabian Schär INJURY [CONFIRMED: SofaScore flag + LiveScore 'injury']; GW18 90' Harvey Barnes→Sven Botman LATE; GW18 81' Matías Fernández-Pardo→William Osula TACTICAL; GW18 62' Jacob Ramsey→Aladji Bamba TACTICAL; GW18 62' Joe Willock→Joelinton TACTICAL; GW18 62' Jacob Murphy→Anthony Elanga TACTICAL

### First-choice players and absences (F14) — generated 2026-12-31 23:18 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Lukáš Horníček | start weight 16 | OK | a | — | — |
| CB | Dan Burn | start weight 16 | **OUT** | s 0% — Suspended until 16 Jan | Fabian Schär | +0.5 to attackers facing them (cap +1.0); −0.5 to this club's own defenders |
| CB | Malick Thiaw | start weight 15 | OK | a 100% | Fabian Schär | — |
| xGI #1 | Harvey Barnes | xGI 8.74 | OK | a | Joe Willock | — |
| xGI #2 | Yoane Wissa | xGI 3.70 | OK | a 100% | Joe Willock | — |
| Penalties #1 (FPL) | Barnes | FPL order | OK | a | Wissa | — |
| Direct FK #1 (FPL) | Hall | FPL order | OK | a 100% | Schär | — |
| Corners (observed) | Lewis Hall | 23 corners taken | OK | a 100% | Jacob Murphy | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 H Liverpool FC: Dan Burn (Lack of Fitness) · GW2 A Tottenham Hotspur: Dan Burn (Ankle Injury) · GW3 H Bournemouth: Dan Burn (Ankle Injury) · GW4 A Leeds United: Dan Burn (Ankle Injury) · GW5 H Hull City: Dan Burn (Ankle Injury) · GW6 A Coventry City: Dan Burn (did not start) · GW7 H Aston Villa: Dan Burn (did not start) · GW8 A Crystal Palace: Malick Thiaw (did not start), Yoane Wissa (did not start) · GW9 H Everton: Malick Thiaw (did not start), Yoane Wissa (did not start) · GW10 A Fulham: all started · GW11 H Arsenal: Yoane Wissa (did not start) · GW12 A Brighton & Hove Albion: Yoane Wissa (did not start) · GW13 H Manchester United: Yoane Wissa (did not start) · GW14 H Sunderland: Yoane Wissa (did not start) · GW15 A Ipswich Town: Yoane Wissa (did not start) · GW16 A Brentford: Yoane Wissa (did not start) · GW17 H Manchester City: Yoane Wissa (ban (yellows)) · GW18 H Nottingham Forest: Yoane Wissa (did not start)

### Next fixtures (all competitions)
- Sun 03 Jan 14:00 UTC · Premier League R19 · A v Chelsea
- Thu 07 Jan 20:00 UTC · Premier League R20 · A v Manchester United
- Mon 11 Jan 19:30 UTC · FA Cup R3 · A v Blackburn Rovers
- Sat 16 Jan 15:00 UTC · Premier League R21 · H v Fulham
- Sat 23 Jan 17:30 UTC · Premier League R22 · A v Arsenal
- Sat 30 Jan 15:00 UTC · Premier League R23 · H v Brighton & Hove Albion

### FPL availability flags (players with league minutes this season)
Burn — Suspended until 16 Jan (0%); Livramento — Hamstring injury - Unknown return date (0%); Woltemade — Has joined Juventus on loan for the rest of the season (0%)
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
- GW16 A Brentford 4–1 · xG 1.63–1.53 · poss 57% · 4-2-3-1 · scorers: Harvey Barnes 34', Joelinton 47', Harvey Barnes 51', Matías Fernández-Pardo 57'
- GW17 H Manchester City 1–2 · xG 0.97–2.16 · poss 50% · 4-1-4-1 · scorers: Jacob Murphy 41'
- GW18 H Nottingham Forest 2–2 · xG 1.49–2.13 · poss 50% · 4-2-3-1 · scorers: Harvey Barnes 10', Harvey Barnes 20'
### Corner takers observed (LiveScore Block L)
- Lewis Hall: 23 corners (2 left, 21 right, 6 short)
- Jacob Murphy: 8 corners (7 left, 1 right, 1 short)
- Harvey Barnes: 7 corners (7 left, 0 right)
- Anthony Elanga: 3 corners (3 left, 0 right)
- Matias Fernandez-Pardo: 2 corners (2 left, 0 right, 1 short)
