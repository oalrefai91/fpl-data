# Manchester United — data doc
*Feeder-written (2026-12-22 07:41 UTC); do not edit. Narrative: `profiles/teams/man-united.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-22 07:41 UTC)
**Manager:** Mauricio Pochettino · **Venue:** Old Trafford · **SofaScore:** https://www.sofascore.com/football/team/manchester-united/35 · **FPL code:** MUN
**Table:** 20th, 11 pts (2W 5D 9L, GF 21 GA 35) · Home 17th (2-2-3, 13:16) · Away 20th (0-3-6, 8:19)
**Standing context (F15):** 22 league games left · points v 4th -18, v 5th -16, v 17th (last safe) -2, v 18th -1 · goal difference -14
**Suspension watch (D7, all players of the club):** Andrey Santos — 🟨 **ONE FROM A BAN** (4/5 before GW19); Maguire — ⚠ 5/5 yellows — at the threshold, check the ban was served; B.Fernandes — 🟨 2 from a ban (3/5); Mbeumo — 🟨 2 from a ban (3/5) [FPL]
**Goal timing & game state (F17, 16 league matches):** goals after 75′ — for 7/21 (33%), against 8/35 (23%) · scored first 4, conceded first 12 (75% of matches), goalless 0 · points from losing positions 5 of 36 (12 matches behind at some point) · points from winning positions 9 of 15 (5 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Mainoo (MID) 13.1/90, hit 8/13; Tielemans (MID) 11.1/90, hit 5/15; Yoro (DEF) 10.6/90, hit 4/11; Dalot (DEF) 7.4/90, hit 3/16; Maguire (DEF) 6.8/90, hit 3/15; Andrey Santos (MID) 11.2/90, hit 2/11
**Manager tenure (F13, SofaScore):** Mauricio Pochettino since 19 Nov 2026 · 8 matches in charge, all competitions (1W 2D 5L) · 16 league matches this season · contract to 30 Jun 2029 · previous club USA · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Liverpool FC — last 4: Nov 2026 Premier League Liverpool FC 4–0 Manchester United (yellows 1–0, reds 0–1, xG 4.35–0.65); May 2026 Premier League Manchester United 3–2 Liverpool FC (yellows 2–2, xG 2.34–0.88); Oct 2025 Premier League Liverpool FC 1–2 Manchester United (yellows 0–2, xG 2.74–1.34); Jan 2025 Premier League Liverpool FC 2–2 Manchester United (yellows 2–4, xG 2.82–1.05) · 13 yellows in 4 | v Manchester City — last 4: Sep 2026 Premier League Manchester United 0–1 Manchester City (yellows 1–2, reds 0–1, xG 1.00–1.10); Jan 2026 Premier League Manchester United 2–0 Manchester City (yellows 2–3, xG 2.24–0.46); Sep 2025 Premier League Manchester City 3–0 Manchester United (yellows 0–0, xG 2.63–1.52); Apr 2025 Premier League Manchester United 0–0 Manchester City (yellows 3–2, xG 0.91–0.49) · 13 yellows in 4 | v Leeds United — last 4: Oct 2026 Premier League Leeds United 1–1 Manchester United (yellows 2–2, xG 1.41–0.92); Apr 2026 Premier League Manchester United 1–2 Leeds United (yellows 3–2, reds 1–0, xG 1.27–2.57); Jan 2026 Premier League Leeds United 1–1 Manchester United (yellows 0–1, xG 0.90–1.59); Feb 2023 Premier League Leeds United 0–2 Manchester United (yellows 2–1, xG 1.81–1.12) · 13 yellows in 4 | v Everton — last 4: Sep 2026 Premier League Everton 2–2 Manchester United (yellows 3–3, xG 1.01–0.69); Feb 2026 Premier League Everton 0–1 Manchester United (yellows 2–3, xG 0.63–1.27); Nov 2025 Premier League Manchester United 0–1 Everton (yellows 2–0, reds 0–1, xG 1.71–0.21); Feb 2025 Premier League Everton 2–2 Manchester United (yellows 4–1, xG 1.91–0.41) · 18 yellows in 4
**Archetype (F5):** used **?** — no code — PPDA missing · signals, last 6 league matches: possession 54.7%, PPDA — (Understat, 0 matches; lower = harder press), opponent offsides forced 1.8/match (line height), fast breaks 1.7/match (season), both sides' xG 4.21/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 14 (permanent 8, loan 0, free 0, loan returns 6) · out 8 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 16 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 29.87 | 3 | Big chances against | 59 | 19 |
| xGOT | 23.03 | 7 | Box shots against | 148 | 12 |
| xA | 19.28 | 4 | Corners against | 71 | 8 |
| Shots | 307 | 1 | Crosses faced | 240 | 5 |
| SoT | 92 | 1 | Dribbled past | 115 | 10 |
| Big chances | 43 | 9 | Errors→shot | 10 | 7 |
| Shots in box | 181 | 4 | GK goals prevented | -2.21 | 16 |
| Corners | 96 | 4 | Clearances | 317 | 20 |
| Crosses | 294 | 7 | Tackles | 279 | 5 |
| Fast breaks | 27 | 4 | Interceptions | 159 | 4 |
| FK shots | 6 | 10 | Def. contributions | 806 | 16 |
| Possession % | 54.88 | 5 | Aerial % | 50.75 | 9 |
| Pass % | 84.25 | 6 | Duel % | 51.59 | 5 |
| Long balls | 512 | 10 | Fouls | 182 | 9 |
| Dribbles | 115 | 8 | Yellows | 34 | 11 |
| Shots against | 200 | 9 | Km covered | 1804 | 19 |
| SoT against | 87 | 17 | Sprints | 1715 | 13 |
Per match: xG 1.87 · xGOT 1.44 · shots 19.2 · shots against 12.5 · big chances 2.7 for / 3.7 against · corners 6.0 / 4.4 · crosses 18.4 / 15.0 · possession 54.9%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11 | A | Liverpool FC | 0–4 | 0.65/— | 4.35/— | 37 | 10/28 | 3/11 | 4/19 | 2/10 | 0/9 | 5/15 | 12/3 v 23/3 | 2/2 |
| 12 | H | Brentford | 0–4 | 2.39/— | 2.43/— | 59 | 25/12 | 8/4 | 15/9 | 8/4 | 2/4 | 5/5 | 16/5 v 14/4 | 1/2 |
| 13 | A | Newcastle United | 1–2 | 1.40/— | 1.97/— | 60 | 13/12 | 3/5 | 8/11 | 4/2 | 2/4 | 3/4 | 10/1 v 18/3 | 3/0 |
| 14 | H | Coventry City | 3–1 | 2.21/— | 1.18/— | 57 | 25/10 | 10/6 | 15/4 | 4/4 | 5/1 | 4/5 | 5/4 v 22/3 | 1/2 |
| 15 | A | Crystal Palace | 1–2 | 2.78/— | 1.86/— | 64 | 25/9 | 8/4 | 19/7 | 7/1 | 2/4 | 10/0 | 27/7 v 5/2 | 3/1 |
| 16 | A | Arsenal | 2–3 | 2.84/— | 1.19/— | 51 | 16/11 | 6/6 | 14/10 | 6/3 | 4/3 | 6/4 | 14/4 v 11/5 | 1/2 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11 | A | Liverpool FC | 0–4 | 4-2-3-1 | 7/15 | 0/1 | 1/0 | 341/581 | 31/70 | Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury) | Gakpo (injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury; doubtful) | Samuel Barrott |
| 12 | H | Brentford | 0–4 | 4-2-3-1 | 9/17 | 3/1 | 0/0 | 532/358 | 63/35 | Yoro (ban (red)), Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury) | Thiago (ban (red)), Hickey (Hamstring Injury), Furo (Knee Surgery), Collins (Knee Injury), Henry (Muscle Injury), Yarmoliuk (Knock Injury; doubtful) | Robert Jones |
| 13 | A | Newcastle United | 1–2 | 4-2-3-1 | 11/15 | 3/3 | 0/0 | 516/336 | 48/67 | Maguire (ban (yellows)), Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury), Mazraoui (Illness; doubtful) | Jaouen (Hamstring Injury), Joelinton (Knock Injury), Fernández-Pardo (Knock Injury), Steur (Illness; doubtful) | Darren England |
| 14 | H | Coventry City | 3–1 | 4-2-3-1 | 14/10 | 1/2 | 0/0 | 550/388 | 61/61 | Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury) | Amenda (Calf Injury), Wright (Muscle Injury), Eccles (Knock Injury), Woolfenden (Knee Injury), Awoniyi (Ankle Injury) | Andy Madley |
| 15 | A | Crystal Palace | 1–2 | 4-2-3-1 | 11/10 | 1/2 | 0/0 | 646/369 | 63/35 | Šeško (Leg Injury), Baleba (Hamstring Injury), Yoro (Hamstring Injury), Martínez (Knock Injury), Ugarte (Cruciate Ligament Injury) | Riad (Knee Injury), Mitchell (Physical Discomfort; doubtful) | Simon Hooper |
| 16 | A | Arsenal | 2–3 | 4-2-3-1 | 12/11 | 4/2 | 0/0 | 516/484 | 63/49 | Šeško (Leg Injury), Baleba (Hamstring Injury), Yoro (Hamstring Injury), Ugarte (Cruciate Ligament Injury), Martínez (Knock Injury; doubtful), Ligt (Knock Injury; doubtful) | Saka (Muscle Injury) | Jarred Gillett |
Per match: fouls 11.4 / 12.0 · yellows 2.19 / 2.00 · reds 2 / 2 (season) · offsides forced 1.6, committed 1.8 · crosses attempted 18.4 / faced 15.0. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (7): xG 2.27 for / 1.92 against per match · Away (9): xG 1.55 / 1.94. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW16 A v Arsenal 2–3 (Sun 20 Dec 16:30 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Senne Lammens | G | 90 | 6.2 | 0.00 | 0.00 | 0 | 0 | 0 | 0 | 42 |
| Noussair Mazraoui | D | 89 | 6.2 | 0.00 | 0.02 | 0 | 0 | 5 | 1 | 59 |
| Harry Maguire | D | 90 | 6.9 | 0.00 | 0.03 | 1 | 0 | 2 | 0 | 70 |
| Luke Shaw | D | 90 | 6.5 | 0.00 | 0.01 | 0 | 0 | 8 | 0 | 71 |
| Diogo Dalot | D | 90 | 6.7 | 0.25 | 0.19 | 1 | 2 | 10 | 0 | 87 |
| Kobbie Mainoo | M | 79 | 6.9 | 0.18 | 0.13 | 1 | 2 | 2 | 0 | 54 |
| Andrey Santos | M | 66 | 6.3 | 0.00 | 0.02 | 0 | 0 | 0 | 0 | 37 |
| Bryan Mbeumo | M | 78 | 6.8 | 0.18 | 0.21 | 3 | 2 | 1 | 1 | 26 |
| Bruno Fernandes | M | 90 | 9.2 | 1.35 | 0.38 | 3 | 5 | 2 | 6 | 91 |
| Mason Mount | M | 45 | 6.3 | 0.35 | 0.01 | 1 | 2 | 2 | 0 | 29 |
| Marcus Rashford | F | 90 | 7 | 0.54 | 0.35 | 1 | 3 | 0 | 2 | 27 |
Subs used: Patrick Dorgu (45'), Youri Tielemans (24'), Shea Lacey (12'), Matheus Cunha (11'), Joshua Zirkzee (1')
Goals: 7' Christos Tzolis (assist Gabriel Magalhães) [opp]; 32' Piero Hincapié (assist Ben White) [opp]; 45' Bruno Fernandes [own, penalty]; 49' Kai Havertz (assist Ben White) [opp]; 52' Bruno Fernandes (assist Marcus Rashford) [own]
Substitutions (own): 46' Patrick Dorgu for Mason Mount; 66' Youri Tielemans for Andrey Santos; 78' Shea Lacey for Bryan Mbeumo; 79' Matheus Cunha for Kobbie Mainoo; 89' Joshua Zirkzee for Noussair Mazraoui
Cards: 35' Mason Mount (yellow, own); 45' Gabriel Magalhães (yellow, opp); 45' Christos Tzolis (yellow, opp); 64' Andrey Santos (yellow, own); 74' Marcus Rashford (yellow, own); 83' Noussair Mazraoui (yellow, own)
**Baseline XI change vs GW15 (4-2-3-1 → 4-2-3-1):** in — Kobbie Mainoo, Marcus Rashford, Noussair Mazraoui; out — Ayden Heaven, Joshua Zirkzee, Youri Tielemans.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 11 | A Liverpool FC | 10' | AGAINST | Dominik Szoboszlai | — | [no Understat] | — |
| 11 | A Liverpool FC | 13' | AGAINST | Florian Wirtz | Rio Ngumoha | [no Understat] | — |
| 11 | A Liverpool FC | 66' | AGAINST | Rio Ngumoha | Bradley Barcola | [no Understat] | — |
| 11 | A Liverpool FC | 82' | AGAINST | Víctor Muñoz | Florian Wirtz | [no Understat] | — |
| 12 | H Brentford | 19' | AGAINST | Callum Wilson | Dango Ouattara | [no Understat] | — |
| 12 | H Brentford | 32' | AGAINST | Callum Wilson | Dango Ouattara | [no Understat] | — |
| 12 | H Brentford | 82' | AGAINST | Kristoffer Ajer | Dango Ouattara | [no Understat] | — |
| 12 | H Brentford | 90' | AGAINST | Kevin Schade | Michael Kayode | [no Understat] | — |
| 13 | A Newcastle United | 30' | AGAINST | Harvey Barnes | Malick Thiaw | [no Understat] | — |
| 13 | A Newcastle United | 85' | AGAINST | Harvey Barnes | Anthony Elanga | [no Understat] | — |
| 13 | A Newcastle United | 88' | FOR | Luke Shaw | Bryan Mbeumo | [no Understat] | — |
| 14 | H Coventry City | 8' | FOR | Matheus Cunha | Bruno Fernandes | [no Understat] | — |
| 14 | H Coventry City | 10' | FOR | Matheus Cunha | Bruno Fernandes | [no Understat] | — |
| 14 | H Coventry City | 30' | FOR | Bruno Fernandes | Diogo Dalot | [no Understat] | — |
| 14 | H Coventry City | 53' | AGAINST | Jack Rudoni | — | penalty | — |
| 15 | A Crystal Palace | 35' | AGAINST | Jean-Philippe Mateta | Darío Osorio | [no Understat] | — |
| 15 | A Crystal Palace | 59' | AGAINST | Jean-Philippe Mateta | Darío Osorio | [no Understat] | — |
| 15 | A Crystal Palace | 81' | FOR | Bryan Mbeumo | Marcus Rashford | [no Understat] | — |
| 16 | A Arsenal | 7' | AGAINST | Christos Tzolis | Gabriel Magalhães | [no Understat] | — |
| 16 | A Arsenal | 32' | AGAINST | Piero Hincapié | Ben White | [no Understat] | — |
| 16 | A Arsenal | 45' | FOR | Bruno Fernandes | — | penalty | — |
| 16 | A Arsenal | 49' | AGAINST | Kai Havertz | Ben White | [no Understat] | — |
| 16 | A Arsenal | 52' | FOR | Bruno Fernandes | Marcus Rashford | [no Understat] | — |
Scored 21: [no Understat] 9, open play 8, penalty 3, own goal 1 · Conceded 35: [no Understat] 19, open play 8, penalty 3, corner 2, set piece 2, own goal 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW14 FOR v Coventry City 8' Matheus Cunha (assist Bruno Fernandes): — no commentary line — · before: 4' Delay over. They are ready to continue. ‹ 4' Substitution, Manchester United. Matthijs de Ligt replaces Leny Yoro because of an injury. ‹ 3' Delay in match because of an injury Leny Yoro (Manchester United).
- GW14 FOR v Coventry City 10' Matheus Cunha (assist Bruno Fernandes): — no commentary line — · before: 9' Attempt saved. Bryan Mbeumo (Manchester United) right footed shot from the right side of the ‹ 8' Goal! Manchester United 1, Coventry City 0. Matheus Cunha (Manchester United) right footed s ‹ 4' Delay over. They are ready to continue.
- GW14 FOR v Coventry City 30' Bruno Fernandes (assist Diogo Dalot): — no commentary line — · before: 29' Yann Gboho (Coventry City) wins a free kick on the left wing. ‹ 29' Foul by Diogo Dalot (Manchester United). ‹ 26' Attempt saved. Victor Torp (Coventry City) right footed shot from outside the box is saved 
- GW14 AG v Coventry City 53' Jack Rudoni [pen]: — no commentary line — · before: 52' Penalty Coventry City. Jack Rudoni draws a foul in the penalty area. ‹ 52' Penalty conceded by Matheus Cunha (Manchester United) after a foul in the penalty area. ‹ 50' Attempt missed. Bryan Mbeumo (Manchester United) left footed shot from the centre of the bo
- GW15 AG v Crystal Palace 35' Jean-Philippe Mateta (assist Darío Osorio): — no commentary line — · before: 33' Attempt missed. Jean-Philippe Mateta (Crystal Palace) header from the centre of the box mis ‹ 32' Attempt missed. Bruno Fernandes (Manchester United) left footed shot from outside the box i ‹ 31' Attempt missed. Bryan Mbeumo (Manchester United) left footed shot from the right side of th
- GW15 AG v Crystal Palace 59' Jean-Philippe Mateta (assist Darío Osorio): — no commentary line — · before: 58' Corner, Manchester United. Conceded by Axel Disasi. ‹ 57' Corner, Manchester United. Conceded by Daichi Kamada. ‹ 56' Delay over. They are ready to continue.
- GW15 FOR v Crystal Palace 81' Bryan Mbeumo (assist Marcus Rashford): — no commentary line — · before: 80' Foul by Anan Khalaili (Crystal Palace). ‹ 80' Patrick Dorgu (Manchester United) wins a free kick in the defensive half. ‹ 79' Daichi Kamada (Crystal Palace) wins a free kick in the defensive half.
- GW16 AG v Arsenal 7' Christos Tzolis (assist Gabriel Magalhães): — no commentary line — · before: 6' Foul by Bruno Fernandes (Manchester United). ‹ 6' Ezri Konsa (Arsenal) wins a free kick on the right wing. ‹  First Half begins.
- GW16 AG v Arsenal 32' Piero Hincapié (assist Ben White): — no commentary line — · before: 30' Attempt saved. Ezri Konsa (Arsenal) header from the left side of the box is saved in the to ‹ 29' Attempt blocked. Noni Madueke (Arsenal) left footed shot from the right side of the box is  ‹ 29' Attempt saved. Piero Hincapié (Arsenal) right footed shot from the centre of the box is sav
- GW16 FOR v Arsenal 45+4' Bruno Fernandes [pen]: — no commentary line — · before: 45+2' Penalty conceded by Gabriel Magalhães (Arsenal) after a foul in the penalty area. ‹ 45+2' Penalty Manchester United. Harry Maguire draws a foul in the penalty area. ‹ 45+2' Gabriel Magalhães (Arsenal) is shown the yellow card for a bad foul.
- GW16 AG v Arsenal 49' Kai Havertz (assist Ben White): — no commentary line — · before: 46' Foul by Ben White (Arsenal). ‹ 46' Bruno Fernandes (Manchester United) wins a free kick in the defensive half. ‹ 46' Ben White (Arsenal) wins a free kick in the defensive half.
- GW16 FOR v Arsenal 52' Bruno Fernandes (assist Marcus Rashford): — no commentary line — · before: 49' Goal! Arsenal 3, Manchester United 1. Kai Havertz (Arsenal) left footed shot from very clos ‹ 46' Foul by Ben White (Arsenal). ‹ 46' Bruno Fernandes (Manchester United) wins a free kick in the defensive half.

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW11 A v Liverpool FC 10' Dominik Szoboszlai: no structured culprit — reports only
- GW11 A v Liverpool FC 13' Florian Wirtz: no structured culprit — reports only
- GW11 A v Liverpool FC 66' Rio Ngumoha: no structured culprit — reports only
- GW11 A v Liverpool FC 82' Víctor Muñoz: no structured culprit — reports only
  · GW11 other flags: Matthijs de Ligt errorLeadToAShot 1
- GW12 H v Brentford 19' Callum Wilson: no structured culprit — reports only
- GW12 H v Brentford 32' Callum Wilson: no structured culprit — reports only
- GW12 H v Brentford 82' Kristoffer Ajer: no structured culprit — reports only
- GW12 H v Brentford 90' Kevin Schade: no structured culprit — reports only
  · GW12 other flags: Leny Yoro lastManTackle 1
- GW13 A v Newcastle United 30' Harvey Barnes: no structured culprit — reports only
- GW13 A v Newcastle United 85' Harvey Barnes: no structured culprit — reports only
  · GW13 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Matheus Cunha [CONFIRMED — SofaScore error flag]
  · GW13 other flags: Leny Yoro errorLeadToAShot 1, clearanceOffLine 1
- GW14 H v Coventry City 53' Jack Rudoni [pen]: Matheus Cunha conceded the penalty [CONFIRMED — SofaScore]
- GW15 A v Crystal Palace 35' Jean-Philippe Mateta: no structured culprit — reports only
- GW15 A v Crystal Palace 59' Jean-Philippe Mateta: no structured culprit — reports only
  · GW15 error leading to a goal (SofaScore, match level — 2 conceded, the goal is not identified): Ayden Heaven [CONFIRMED — SofaScore error flag]
  · GW15 other flags: Mason Mount errorLeadToAShot 1
- GW16 A v Arsenal 7' Christos Tzolis: no structured culprit — reports only
- GW16 A v Arsenal 32' Piero Hincapié: Marcus Rashford [DERIVED — LiveScore: 'side, Manchester United. Marcus Rashford is caught offside.']
- GW16 A v Arsenal 49' Kai Havertz: no structured culprit — reports only
  · GW16 other flags: Diogo Dalot errorLeadToAShot 1

### xG by situation (E5, Understat, 8 matches: GW1, 2, 3, 4, 5, 6, 7, 8)
| Situation | Shots for | xG for | Goals for | Shots against | xG against | Goals against |
|---|---|---|---|---|---|---|
| open play | 117 | 11.22 | 8 | 66 | 9.70 | 8 |
| corner | 31 | 1.37 | 0 | 13 | 2.32 | 2 |
| set piece | 4 | 0.17 | 0 | 9 | 1.52 | 2 |
| direct FK | 3 | 0.12 | 0 | 0 | 0.00 | 0 |
| penalty | 1 | 0.76 | 1 | 0 | 0.00 | 0 |
Totals per match: xG 1.71 (npxG 1.61) for, xGA 1.69 (np 1.69) against · dead-ball share of xG 18% for, 28% against · penalties won 1, conceded 0 (E9; includes missed).

**Corner shot zones (E6, Understat; lane from the attacking team's view, side of delivery not published):** for — 31 shots, xG 1.37, 0 goals, headed 10: penalty area, central 11 shots, xG 0.69, 0 goals; 6-yard box, central 3 shots, xG 0.25, 0 goals; outside box, central 7 shots, xG 0.18, 0 goals · against — 13 shots conceded, xG 2.32, 2 goals, headed 3: 6-yard box, central 3 shots, xG 1.51, 1 goals; penalty area, central 2 shots, xG 0.59, 1 goals; outside box, central 5 shots, xG 0.13, 0 goals. Delivery type (in/out-swinging) and first-contact winner are video items — see the narrative Set pieces block.

**Set-piece defending (F10, 8 league matches):** corners faced 29 · corner shots conceded 13 (headed 3), xG 2.32, goals 2 · xG per corner faced 0.080 (rank 2 of 20, 1 = weakest) · weak zone: six-yard box (1.53 xG, 66% of theirs v 65% league) · signal: **WEAK — positive pairing for opposing aerial targets** [DERIVED] · scheme: not recorded  (claude/set-piece-takers.md)

**Corners (E10 data layer):** observed takers GW1–16 [CONFIRMED — LiveScore Block L, 70 corners; side L/R as LiveScore records it; foot from SofaScore]: Bruno Fernandes 32 (26L/6R, 11 short, right foot); Bryan Mbeumo 22 (0L/22R, 3 short, left foot); Amad Diallo 5 (1L/4R, 1 short, left foot); Mason Mount 5 (3L/2R, right foot). First contact on corners that ended in a shot (Understat) — for: Diogo Dalot 4 (1 headed), Lisandro Martínez 4, Harry Maguire 3 (3 headed), Kobbie Mainoo 3, Matheus Cunha 2 (2 headed) · against (who beat them): Dara O&#039;Shea 1 (1 headed), Tarik Muharemovic 1 (1 headed), Rayan 1 (1 headed), Oliver McBurnie 1, Semi Ajayi 1 — 1 goal. Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 41.2 (rank 7 of 20, 1 = highest line) · block length 20.4 (rank 6, 1 = most compact) · width 64.4. Per match: GW11 A v Liverpool FC 4-2-3-1: back line 31, front 50, length 18, width 69 (37% poss); GW12 H v Brentford 4-2-3-1: back line 42, front 62, length 20, width 61 (59% poss); GW13 A v Newcastle United 4-2-3-1: back line 39, front 59, length 20, width 68 (60% poss); GW14 H v Coventry City 4-2-3-1: back line 41, front 61, length 21, width 60 (57% poss); GW15 A v Crystal Palace 4-2-3-1: back line 43, front 61, length 17, width 60 (64% poss); GW16 A v Arsenal 4-2-3-1: back line 42, front 68, length 25, width 58 (51% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 1 league match(es) v LB-coded sides — xG 4.77/match and 3.0 pts/match v 1.67 and 0.5 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW2 H v Ipswich Town 5–2, xG 4.77, box shots 19, poss 60%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Fernandes 6, Rashford 3, Mbeumo 2** · FPL editorial order: B.Fernandes #1, Mbeumo #2, Mount #3
- Direct free-kick shooters: **Rashford 2, Fernandes 1** · FPL order: B.Fernandes #1, Mbeumo #2, Rashford #3
- Penalties taken: **Fernandes 1** · FPL order: B.Fernandes #1, Mbeumo #2, Tielemans #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Fernandes 2, Dorgu 1**
- Corner targets (headed shots from corners): **Maguire 3, Cunha 2, Heaven 1, Dalot 1** · corner shots 31

**Through-ball suppliers (Block P, PL/Opta, season):** Bruno Fernandes 17 (1.13/90, percentile 99, 1350 min); Joshua Zirkzee 3 (0.78/90, percentile 96, 347 min); Youri Tielemans 9 (0.77/90, percentile 96, 1058 min); Matheus Cunha 6 (0.61/90, percentile 94, 887 min); Mason Mount 2 (0.43/90, percentile 87, 421 min); Kobbie Mainoo 3 (0.29/90, percentile 78, 942 min) · club total 49 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 370 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 11.72, field tilt 81.2, possession 71.8%, box entries 20, direct speed 2.3, SCA 41; GW2: PPDA 7.76, field tilt 66.3, possession 59.6%, box entries 20, direct speed 1.99, SCA 62; GW3: PPDA 14, field tilt 40.8, possession 54.2%, box entries 15, direct speed 1.65, SCA 26; GW4: PPDA 7.26, field tilt 70.2, possession 55%, box entries 17, direct speed 2.57, SCA 29; GW5: PPDA 17.33, field tilt 71.7, possession 57.5%, box entries 19, direct speed 1.72, SCA 57; GW6: PPDA 7.7, field tilt 46.1, possession 49.6%, box entries 13, direct speed 2.97, SCA 23; GW7: PPDA 17.23, field tilt 40.1, possession 38.9%, box entries 9, direct speed 2.8, SCA 26; GW8: PPDA 10.21, field tilt 63.2, possession 62.2%, box entries 10, direct speed 2.35, SCA 32; GW9: PPDA 13.97, field tilt 37.6, possession 41.4%, box entries 12, direct speed 3.08, SCA 21; GW10: PPDA 7.09, field tilt 72.3, possession 55.9%, box entries 22, direct speed 2.82, SCA 49; GW11: PPDA 16.7, field tilt 15, possession 36.5%, box entries 5, direct speed 2.86, SCA 19; GW12: PPDA 7.76, field tilt 64.4, possession 58.9%, box entries 16, direct speed 2.48, SCA 48; GW13: PPDA 7.84, field tilt 52.4, possession 59.4%, box entries 10, direct speed 2.43, SCA 25; GW14: PPDA 9.15, field tilt 59.6, possession 56.5%, box entries 16, direct speed 2.21, SCA 46; GW15: PPDA 10.1, field tilt 76, possession 63.6%, box entries 20, direct speed 1.64, SCA 50

**Zone 14 (C13, SofaScore heat-map points, 16 league matches):** for 38.2/match (rank 4 of 20) · conceded 27.8/match (rank 12 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 9.2/match · allowed 4.2/match · PPDA 12.5. Per match for/allowed: GW3 7/7; GW4 12/2; GW5 15/5; GW6 8/9; GW7 4/5; GW8 6/2 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Senne Lammens (16, 3/3)
- DEF: Diogo Dalot (15, 3/3), Harry Maguire (14, 3/3), Luke Shaw (10, 3/3), Noussair Mazraoui (4, 1/3)
- MID: Bruno Fernandes (15, 3/3), Andrey Santos (12, 3/3), Youri Tielemans (12, 2/3), Mason Mount (10, 3/3), Kobbie Mainoo (7, 1/3)
- FWD: Bryan Mbeumo (14, 3/3)
- Contested slots: D Noussair Mazraoui 4 v Ayden Heaven 4; M Kobbie Mainoo 7 v Amad Diallo 6 · Excluded (FPL flag): Leny Yoro — Hamstring injury - Unknown return date; Lisandro Martínez — Unspecified injury - 50% chance of playing
- Absent last match (E12, SofaScore list): Šeško (Leg Injury), Baleba (Hamstring Injury), Yoro (Hamstring Injury), Ugarte (Cruciate Ligament Injury), Martínez (Knock Injury; doubtful), Ligt (Knock Injury; doubtful)
- Substitutions this season (C3): GW14 46' Luke Shaw→Ayden Heaven HALF-TIME; GW14 4' Leny Yoro→Matthijs de Ligt INJURY [CONFIRMED: SofaScore flag + LiveScore 'injury']; GW15 87' Diogo Dalot→Amad Diallo LATE; GW15 72' Andrey Santos→Shea Lacey CHASING; GW15 63' Ayden Heaven→Patrick Dorgu CHASING; GW15 63' Youri Tielemans→Kobbie Mainoo CHASING; GW15 46' Joshua Zirkzee→Marcus Rashford HALF-TIME; GW16 89' Noussair Mazraoui→Joshua Zirkzee CARD-RISK; GW16 79' Kobbie Mainoo→Matheus Cunha CHASING; GW16 78' Bryan Mbeumo→Shea Lacey CHASING; GW16 66' Andrey Santos→Youri Tielemans CARD-RISK; GW16 46' Mason Mount→Patrick Dorgu HALF-TIME

### First-choice players and absences (F14) — generated 2026-12-22 07:41 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Senne Lammens | start weight 16 | OK | a | — | — |
| CB | Harry Maguire | start weight 14 | OK | a 100% | Noussair Mazraoui | — |
| CB | Lisandro Martínez | start weight 5 | DOUBT | d 50% — Unspecified injury - 50% chance of playing | Noussair Mazraoui | — |
| xGI #1 | Bruno Fernandes | xGI 10.70 | OK | a 100% | Matheus Cunha | — |
| xGI #2 | Bryan Mbeumo | xGI 9.28 | OK | a | Matheus Cunha | — |
| Penalties #1 (FPL) | B.Fernandes | FPL order | OK | a 100% | Mbeumo | — |
| Direct FK #1 (FPL) | B.Fernandes | FPL order | OK | a 100% | Mbeumo | — |
| Corners (observed) | Bruno Fernandes | 32 corners taken | OK | a 100% | Bryan Mbeumo | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 A Hull City: Lisandro Martínez (did not start) · GW2 H Ipswich Town: all started · GW3 A Everton: all started · GW4 H Manchester City: all started · GW5 A Fulham: all started · GW6 H Tottenham Hotspur: all started · GW7 A Leeds United: all started · GW8 H Bournemouth: Lisandro Martínez (did not start), Bruno Fernandes (did not start) · GW9 A Chelsea: all started · GW10 H Aston Villa: Lisandro Martínez (ban (cards)) · GW11 A Liverpool FC: Harry Maguire (did not start) · GW12 H Brentford: Bryan Mbeumo (did not start) · GW13 A Newcastle United: Harry Maguire (ban (yellows)), Bryan Mbeumo (did not start) · GW14 H Coventry City: Lisandro Martínez (did not start) · GW15 A Crystal Palace: Lisandro Martínez (Knock Injury) · GW16 A Arsenal: Lisandro Martínez (Knock Injury)

### Next fixtures (all competitions)
- Sun 27 Dec 16:30 UTC · Premier League R17 · H v Nottingham Forest
- Wed 30 Dec 19:30 UTC · Premier League R18 · H v Sunderland
- Sat 02 Jan 12:30 UTC · Premier League R19 · A v Brighton & Hove Albion
- Thu 07 Jan 20:00 UTC · Premier League R20 · H v Newcastle United
- Sun 10 Jan 16:30 UTC · FA Cup R3 · A v Chelsea
- Sat 16 Jan 17:30 UTC · Premier League R21 · A v Aston Villa

### FPL availability flags (players with league minutes this season)
Baleba — Hamstring injury - Expected back 1 Feb (0%); De Ligt — Unspecified injury - 75% chance of playing (75%); Martinez — Unspecified injury - 50% chance of playing (50%); Yoro — Hamstring injury - Unknown return date (0%); Šeško — Shin injury - Unknown return date (0%)
<!-- AUTO:END -->
### Match-log facts (FX-09, one line per league match)
- GW1 A Hull City 0–2 · xG 1.83–1.01 · poss 72% · 4-2-3-1 · scorers: none
- GW2 H Ipswich Town 5–2 · xG 4.77–2.06 · poss 60% · 4-2-3-1 · scorers: Bruno Fernandes 40', Jacob Greaves 56', Bruno Fernandes 61', Bruno Fernandes 68', Bryan Mbeumo 82'
- GW3 A Everton 2–2 · xG 0.69–1.01 · poss 55% · 4-2-3-1 · scorers: Bryan Mbeumo 46', Benjamin Šeško 88'
- GW4 H Manchester City 0–1 · xG 1–1.10 · poss 55% · 4-2-3-1 · scorers: none
- GW5 A Fulham 1–1 · xG 1.60–1.62 · poss 58% · 4-2-3-1 · scorers: Matheus Cunha 89'
- GW6 H Tottenham Hotspur 1–1 · xG 0.80–1.62 · poss 50% · 4-2-3-1 · scorers: Bryan Mbeumo 73'
- GW7 A Leeds United 1–1 · xG 0.92–1.41 · poss 39% · 4-2-3-1 · scorers: Bryan Mbeumo 35'
- GW8 H Bournemouth 0–3 · xG 1.17–2.15 · poss 63% · 4-2-3-1 · scorers: none
- GW9 A Chelsea 0–2 · xG 1.24–3 · poss 42% · 4-2-3-1 · scorers: none
- GW10 H Aston Villa 4–4 · xG 3.55–2.88 · poss 56% · 4-2-3-1 · scorers: Bruno Fernandes 16', Youri Tielemans 44', Patrick Dorgu 90', Joshua Zirkzee 90'
- GW11 A Liverpool FC 0–4 · xG 0.65–4.35 · poss 37% · 4-2-3-1 · scorers: none
- GW12 H Brentford 0–4 · xG 2.39–2.43 · poss 59% · 4-2-3-1 · scorers: none
- GW13 A Newcastle United 1–2 · xG 1.40–1.97 · poss 60% · 4-2-3-1 · scorers: Luke Shaw 88'
- GW14 H Coventry City 3–1 · xG 2.21–1.18 · poss 57% · 4-2-3-1 · scorers: Matheus Cunha 8', Matheus Cunha 10', Bruno Fernandes 30'
- GW15 A Crystal Palace 1–2 · xG 2.78–1.86 · poss 64% · 4-2-3-1 · scorers: Bryan Mbeumo 81'
- GW16 A Arsenal 2–3 · xG 2.84–1.19 · poss 51% · 4-2-3-1 · scorers: Bruno Fernandes 45', Bruno Fernandes 52'
### Corner takers observed (LiveScore Block L)
- Bruno Fernandes: 32 corners (26 left, 6 right, 11 short)
- Bryan Mbeumo: 22 corners (0 left, 22 right, 3 short)
- Amad Diallo: 5 corners (1 left, 4 right, 1 short)
- Mason Mount: 5 corners (3 left, 2 right)
- Matheus Cunha: 4 corners (4 left, 0 right)
- Shea Lacey: 1 corners (0 left, 1 right)
- Youri Tielemans: 1 corners (0 left, 1 right, 1 short)
