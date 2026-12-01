# Manchester United — data doc
*Feeder-written (2026-12-01 07:47 UTC); do not edit. Narrative: `profiles/teams/man-united.md`. Detailed rows keep the last 6 matches (FX-17).*

<!-- AUTO:START — machine-written from SofaScore + FPL; do not edit inside the markers -->
## Data block (SofaScore, fetched 2026-12-01 07:47 UTC)
**Manager:** Mauricio Pochettino · **Venue:** Old Trafford · **SofaScore:** https://www.sofascore.com/football/team/manchester-united/35 · **FPL code:** MUN
**Table:** 19th, 8 pts (1W 5D 6L, GF 14 GA 27) · Home 19th (1-2-3, 10:15) · Away 18th (0-3-3, 4:12)
**Standing context (F15):** 26 league games left · points v 4th -14, v 5th -13, v 17th (last safe) -3, v 18th -1 · goal difference -13
**Suspension watch (D7, all players of the club):** Maguire — ⛔ SUSPENDED (Suspended until 5 Dec) [FPL]
**Goal timing & game state (F17, 12 league matches):** goals after 75′ — for 5/14 (36%), against 7/27 (26%) · scored first 3, conceded first 9 (75% of matches), goalless 0 · points from losing positions 5 of 27 (9 matches behind at some point) · points from winning positions 6 of 12 (4 matches ahead)
**DefCon candidates (F11, FPL defensive_contribution; hit = DEF ≥10, MID/FWD ≥12 in a GW):** Mainoo (MID) 14.1/90, hit 7/10; Tielemans (MID) 10.8/90, hit 4/11; Yoro (DEF) 10.2/90, hit 3/9; Maguire (DEF) 7.6/90, hit 3/12; Dalot (DEF) 7.0/90, hit 2/12; Martinez (DEF) 6.0/90, hit 2/10
**Manager tenure (F13, SofaScore):** Mauricio Pochettino since 19 Nov 2026 · 3 matches in charge, all competitions (0W 1D 2L) · 12 league matches this season · contract to 30 Jun 2029 · previous club USA · interim flag not published by SofaScore
**Rivalry record (F18, SofaScore h2h, competitive meetings):** v Liverpool FC — last 4: Nov 2026 Premier League Liverpool FC 4–0 Manchester United (yellows 1–0, reds 0–1, xG 4.35–0.65); May 2026 Premier League Manchester United 3–2 Liverpool FC (yellows 2–2, xG 2.34–0.88); Oct 2025 Premier League Liverpool FC 1–2 Manchester United (yellows 0–2, xG 2.74–1.34); Jan 2025 Premier League Liverpool FC 2–2 Manchester United (yellows 2–4, xG 2.82–1.05) · 13 yellows in 4 | v Manchester City — last 4: Sep 2026 Premier League Manchester United 0–1 Manchester City (yellows 1–2, reds 0–1, xG 1.00–1.10); Jan 2026 Premier League Manchester United 2–0 Manchester City (yellows 2–3, xG 2.24–0.46); Sep 2025 Premier League Manchester City 3–0 Manchester United (yellows 0–0, xG 2.63–1.52); Apr 2025 Premier League Manchester United 0–0 Manchester City (yellows 3–2, xG 0.91–0.49) · 13 yellows in 4 | v Leeds United — last 4: Oct 2026 Premier League Leeds United 1–1 Manchester United (yellows 2–2, xG 1.41–0.92); Apr 2026 Premier League Manchester United 1–2 Leeds United (yellows 3–2, reds 1–0, xG 1.27–2.57); Jan 2026 Premier League Leeds United 1–1 Manchester United (yellows 0–1, xG 0.90–1.59); Feb 2023 Premier League Leeds United 0–2 Manchester United (yellows 2–1, xG 1.81–1.12) · 13 yellows in 4 | v Everton — last 4: Sep 2026 Premier League Everton 2–2 Manchester United (yellows 3–3, xG 1.01–0.69); Feb 2026 Premier League Everton 0–1 Manchester United (yellows 2–3, xG 0.63–1.27); Nov 2025 Premier League Manchester United 0–1 Everton (yellows 2–0, reds 0–1, xG 1.71–0.21); Feb 2025 Premier League Everton 2–2 Manchester United (yellows 4–1, xG 1.91–0.41) · 18 yellows in 4
**Archetype (F5):** used **?** — no code — gap — only 2 of the last 6 GWs have PPDA and possession (needs 3) · signals, last 6 league matches: possession 49.3%, PPDA 14.6 (Understat, 2 matches; lower = harder press), opponent offsides forced 1.5/match (line height), fast breaks 1.9/match (season), both sides' xG 4.36/match (openness). Rule: HP = PPDA among the 5 lowest in the league · PM = possession ≥ 52% · LB = possession ≤ 47.5% and PPDA ≥ league median · TR = the rest (last 6 league matches; checked in that order; needs ≥ 3 GWs with both PPDA and possession, else the hand-set code fills the gap; margin rule Q-86: a code moves from last week's only when every cut is cleared by 0.6 PPDA / 1.5 possession points, otherwise last week's code is held).
**Squad changes (F20, since 01 Jun 2026):** in 14 (permanent 8, loan 0, free 0, loan returns 6) · out 8 — full list in `claude/squad-changes.md`.

### Season statistics — value and league rank of 20 (after 12 matches)
| Metric | Value | Rank | Metric | Value | Rank |
|---|---|---|---|---|---|
| xG | 20.63 | 5 | Big chances against | 47 | 20 |
| xGOT | 15.36 | 11 | Box shots against | 116 | 13 |
| xA | 13.41 | 4 | Corners against | 58 | 11 |
| Shots | 228 | 1 | Crosses faced | 184 | 4 |
| SoT | 65 | 2 | Dribbled past | 95 | 14 |
| Big chances | 30 | 10 | Errors→shot | 7 | 7 |
| Shots in box | 125 | 4 | GK goals prevented | -3.07 | 19 |
| Corners | 73 | 3 | Clearances | 234 | 19 |
| Crosses | 238 | 5 | Tackles | 210 | 4 |
| Fast breaks | 23 | 2 | Interceptions | 141 | 2 |
| FK shots | 6 | 7 | Def. contributions | 625 | 15 |
| Possession % | 53.83 | 7 | Aerial % | 49.23 | 12 |
| Pass % | 84.76 | 6 | Duel % | 50.99 | 8 |
| Long balls | 372 | 11 | Fouls | 134 | 9 |
| Dribbles | 87 | 9 | Yellows | 25 | 12 |
| Shots against | 158 | 10 | Km covered | 1339 | 19 |
| SoT against | 66 | 17 | Sprints | 1294 | 14 |
Per match: xG 1.72 · xGOT 1.28 · shots 19.0 · shots against 13.2 · big chances 2.5 for / 3.9 against · corners 6.1 / 4.8 · crosses 19.8 / 15.3 · possession 53.8%. Note: SofaScore does not publish team xGA; use the opponents' xG in the match table below.

### Matches this season (league) — attack and defence, for/against
| GW | H/A | Opponent | Score | xG for (Opta/Understat) | xG ag (Opta/Understat) | Poss % | Shots | SoT | In box | Blocked | Big ch. | Corners | Crosses (att/comp) | Offsides forced/committed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7 | A | Leeds United | 1–1 | 0.92/1.08 | 1.41/1.43 | 39 | 13/12 | 3/5 | 6/10 | 6/1 | 2/2 | 3/2 | 10/2 v 29/4 | 2/3 |
| 8 | H | Bournemouth | 0–3 | 1.17/0.84 | 2.15/2.56 | 63 | 17/10 | 5/4 | 8/9 | 5/1 | 0/6 | 5/4 | 16/3 v 12/4 | 1/0 |
| 9 | A | Chelsea | 0–2 | 1.24/— | 3/— | 42 | 12/19 | 5/10 | 7/13 | 3/3 | 4/4 | 7/8 | 13/3 v 14/4 | 3/2 |
| 10 | H | Aston Villa | 4–4 | 3.55/— | 2.88/— | 56 | 26/12 | 9/6 | 14/10 | 7/2 | 6/5 | 8/1 | 30/5 v 5/2 | 0/2 |
| 11 | A | Liverpool FC | 0–4 | 0.65/— | 4.35/— | 37 | 10/28 | 3/11 | 4/19 | 2/10 | 0/9 | 5/15 | 12/3 v 23/3 | 2/2 |
| 12 | H | Brentford | 0–4 | 2.39/— | 2.43/— | 59 | 25/12 | 8/4 | 15/9 | 8/4 | 2/4 | 5/5 | 16/5 v 14/4 | 1/2 |
Crosses = sum of every player's attempted/completed crosses in the match (SofaScore per-player stats); offsides forced = the opponent's offsides. Two xG providers: Opta (SofaScore/FPL) and Understat — different models, both kept.

### Matches this season (league) — discipline, shape and absences
| GW | H/A | Opponent | Score | Formation | Fouls for/ag | Yellows for/ag | Reds for/ag | Passes for/ag | Final-third entries for/ag | Absent (own) | Absent (opponent) | Referee |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7 | A | Leeds United | 1–1 | 4-2-3-1 | 5/16 | 2/2 | 0/0 | 354/532 | 59/73 | Šeško (Shin Injury), Ugarte (Cruciate Ligament Injury), Dorgu (Hamstring Injury), Heaton (Abdominal Injury), Mainoo (Knock Injury; doubtful), Shaw (Knock Injury; doubtful) | Rodon (Hamstring Injury), Joseph (Knee Injury), James (Back Injury; doubtful) | Darren England |
| 8 | H | Bournemouth | 0–3 | 4-2-3-1 | 13/17 | 4/1 | 0/0 | 649/374 | 58/62 | Šeško (Shin Injury), Ugarte (Cruciate Ligament Injury), Dorgu (Hamstring Injury), Rashford (Hip Injury; doubtful) | Scott (Muscle Injury), Tóth (Hamstring Injury), Araujo (Thigh Injury) | Jarred Gillett |
| 9 | A | Chelsea | 0–2 | 4-2-3-1 | 20/8 | 6/1 | 1/0 | 396/561 | 48/50 | Šeško (Shin Injury), Shaw (Knock Injury), Ugarte (Cruciate Ligament Injury), Dorgu (Hamstring Injury), Rashford (Hip Injury; doubtful) | Anselmino (Physical Discomfort), Martínez (Broken Jaw), Hato (Knock Injury), Pedro (Muscle Injury), Lacroix (Hamstring Injury), James (Knee Injury) | Peter Bankes |
| 10 | H | Aston Villa | 4–4 | 4-2-3-1 | 18/9 | 1/1 | 0/0 | 502/410 | 58/46 | Martínez (ban (cards)), Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury) | Cash (ban (yellows)), Onana (Cruciate Ligament Injury), Ruggeri (Hamstring Injury) | Chris Kavanagh |
| 11 | A | Liverpool FC | 0–4 | 4-2-3-1 | 7/15 | 0/1 | 1/0 | 341/581 | 31/70 | Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury) | Gakpo (injury), Ekitiké (Achilles Tendon Injury), Gravenberch (Heel Injury; doubtful) | Samuel Barrott |
| 12 | H | Brentford | 0–4 | 4-2-3-1 | 9/17 | 3/1 | 0/0 | 532/358 | 63/35 | Yoro (ban (red)), Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury) | Thiago (ban (red)), Hickey (Hamstring Injury), Furo (Knee Surgery), Collins (Knee Injury), Henry (Muscle Injury), Yarmoliuk (Knock Injury; doubtful) | Robert Jones |
Per match: fouls 11.2 / 12.2 · yellows 2.17 / 1.92 · reds 2 / 2 (season) · offsides forced 1.4, committed 1.9 · crosses attempted 19.8 / faced 15.3. Absent = SofaScore missing-players list at kick-off (E12; '—' = none listed or not captured for that match).
Home (6): xG 2.28 for / 2.04 against per match · Away (6): xG 1.16 / 2.07. [INSUFFICIENT SAMPLE until 4 home + 4 away — flat ±0.5 venue term applies in the model]

### Last league match — GW12 H v Brentford 0–4 (Sat 28 Nov 15:00 UTC) — formation 4-2-3-1
| Player | Pos | Min | Rating | xG | xA | KP | Shots | CBIT | Crosses | Touches |
|---|---|---|---|---|---|---|---|---|---|---|
| Senne Lammens | G | 90 | 4.8 | 0.00 | 0.00 | 0 | 0 | 0 | 0 | 31 |
| Diogo Dalot | D | 90 | 6.3 | 0.00 | 0.41 | 3 | 0 | 7 | 1 | 66 |
| Leny Yoro | D | 90 | 6.4 | 0.00 | 0.02 | 1 | 0 | 8 | 0 | 64 |
| Harry Maguire | D | 90 | 6.5 | 0.45 | 0.02 | 0 | 4 | 6 | 0 | 75 |
| Lisandro Martínez | D | 45 | 6.1 | 0.05 | 0.01 | 0 | 1 | 5 | 0 | 32 |
| Youri Tielemans | M | 83 | 7.2 | 0.06 | 0.05 | 1 | 1 | 2 | 2 | 64 |
| Kobbie Mainoo | M | 90 | 7.1 | 0.06 | 0.09 | 1 | 2 | 3 | 0 | 85 |
| Amad Diallo | M | 45 | 6.8 | 0.31 | 0.30 | 2 | 1 | 3 | 4 | 30 |
| Bruno Fernandes | M | 90 | 6.8 | 0.19 | 0.26 | 3 | 5 | 2 | 2 | 79 |
| Patrick Dorgu | M | 70 | 6.4 | 0.67 | 0.01 | 0 | 3 | 1 | 2 | 32 |
| Joshua Zirkzee | F | 63 | 6.5 | 0.14 | 0.12 | 1 | 2 | 3 | 1 | 37 |
Subs used: Luke Shaw (45'), Bryan Mbeumo (45'), Matheus Cunha (27'), Shea Lacey (20'), Mason Mount (12')
Goals: 19' Callum Wilson (assist Dango Ouattara) [opp]; 32' Callum Wilson (assist Dango Ouattara) [opp]; 82' Kristoffer Ajer (assist Dango Ouattara) [opp]; 90' Kevin Schade (assist Michael Kayode) [opp]
Substitutions (own): 46' Bryan Mbeumo for Amad Diallo; 46' Luke Shaw for Lisandro Martínez; 63' Matheus Cunha for Joshua Zirkzee; 70' Shea Lacey for Patrick Dorgu; 83' Mason Mount for Youri Tielemans
Cards: 35' Lisandro Martínez (yellow, own); 49' Leny Yoro (yellow, own); 86' Harry Maguire (yellow, own); 90' Fabio Carvalho (yellow, opp)
**Baseline XI change vs GW11 (4-2-3-1 → 4-2-3-1):** in — Amad Diallo, Harry Maguire, Joshua Zirkzee; out — Bryan Mbeumo, Matheus Cunha, Matthijs de Ligt.

### Goals for and against (E1 — SofaScore incidents; type = Understat situation)
| GW | Opp | Min | For/Ag | Scorer | Assist | Type | xG of shot |
|---|---|---|---|---|---|---|---|
| 7 | A Leeds United | 35' | FOR | Bryan Mbeumo | Youri Tielemans | open play | 0.41 |
| 7 | A Leeds United | 51' | AGAINST | Dominic Calvert-Lewin | Tarik Muharemović | corner | 0.56 |
| 8 | H Bournemouth | 38' | AGAINST | Rayan | Justin Kluivert | set piece | 0.18 |
| 8 | H Bournemouth | 43' | AGAINST | Marcus Tavernier | Adrien Truffert | open play | 0.55 |
| 8 | H Bournemouth | 71' | AGAINST | Evanilson | Lewis Cook | open play | 0.39 |
| 9 | A Chelsea | 50' | AGAINST | Morgan Rogers | Roméo Lavia | [no Understat] | — |
| 9 | A Chelsea | 64' | AGAINST | Cole Palmer | — | penalty | — |
| 10 | H Aston Villa | 1' | AGAINST | Alysson | John McGinn | [no Understat] | — |
| 10 | H Aston Villa | 4' | AGAINST | Nicolas Jackson | — | [no Understat] | — |
| 10 | H Aston Villa | 16' | FOR | Bruno Fernandes | — | penalty | — |
| 10 | H Aston Villa | 44' | FOR | Youri Tielemans | Noussair Mazraoui | [no Understat] | — |
| 10 | H Aston Villa | 48' | AGAINST | John McGinn | — | penalty | — |
| 10 | H Aston Villa | 53' | AGAINST | Leon Goretzka | Nicolas Jackson | [no Understat] | — |
| 10 | H Aston Villa | 90' | FOR | Patrick Dorgu | Bruno Fernandes | [no Understat] | — |
| 10 | H Aston Villa | 90' | FOR | Joshua Zirkzee | Patrick Dorgu | [no Understat] | — |
| 11 | A Liverpool FC | 10' | AGAINST | Dominik Szoboszlai | — | [no Understat] | — |
| 11 | A Liverpool FC | 13' | AGAINST | Florian Wirtz | Rio Ngumoha | [no Understat] | — |
| 11 | A Liverpool FC | 66' | AGAINST | Rio Ngumoha | Bradley Barcola | [no Understat] | — |
| 11 | A Liverpool FC | 82' | AGAINST | Víctor Muñoz | Florian Wirtz | [no Understat] | — |
| 12 | H Brentford | 19' | AGAINST | Callum Wilson | Dango Ouattara | [no Understat] | — |
| 12 | H Brentford | 32' | AGAINST | Callum Wilson | Dango Ouattara | [no Understat] | — |
| 12 | H Brentford | 82' | AGAINST | Kristoffer Ajer | Dango Ouattara | [no Understat] | — |
| 12 | H Brentford | 90' | AGAINST | Kevin Schade | Michael Kayode | [no Understat] | — |
Scored 14: open play 8, [no Understat] 3, penalty 2, own goal 1 · Conceded 27: [no Understat] 12, open play 8, corner 2, set piece 2, penalty 2, own goal 1. Counter-attack goals are not tagged by any provider — narrative only.

### Goal build-up (LiveScore Block L, last 3 league matches; key pass = the pass before the assist)
- GW10 AG v Aston Villa 1' Alysson Edward (assist John McGinn, key pass Nicolas Jackson): G O O O A A A L - Alysson Edward scores with the left foot! · before: 1' John McGinn creates a scoring opportunity for his teammate ‹ 1' The pitch is in fantastic condition today and the players are enjoying the surface. ‹ 1' Welcome to tonights game where the floodlight surrounds the pitch.
- GW10 AG v Aston Villa 4' Nicolas Jackson: G O O O A A A L - Nicolas Jackson reacts first on the loose ball and puts it away with the right! · before: 4' Good effort by Alysson Edward as he directs a shot on target, but the keeper saves it ‹ 4' Leny Yoro from Manchester United intercepts a cross aimed towards the box. ‹ 4' The ref blows his whistle. Noussair Mazraoui charged Johan Manzambi from behind and it's a f
- GW10 FOR v Aston Villa 16' Bruno Fernandes [pen]: G O O O A A A L - Bruno Fernandes from Manchester United puts it away from the penalty spot with the right foot! Zion Suzuki chose the wrong side. · before: 15' After VAR check, the referee decided to stay with the initial call - penalty for Manchester ‹ 14' VAR - PENALTY! - The referee has stopped the play. VAR check in progress, a potential penal ‹ 13' Manchester United with a potentially dangerous attack.
- GW10 FOR v Aston Villa 44' Youri Tielemans (assist Noussair Mazraoui, key pass Amad Diallo): G O O O A A A L - Youri Tielemans scores with the left foot! · before: 44' Noussair Mazraoui creates a scoring opportunity for his teammate ‹ 44' Manchester United start a counter attack. ‹ 43' Zion Suzuki makes a crucial save!
- GW10 AG v Aston Villa 48' John McGinn [pen]: G O O O A A A L - John McGinn from Aston Villa puts it away from the penalty spot with the left foot! Senne Lammens chose the wrong side. · before: 47' PENALTY - Diogo Dalot from Manchester United concedes a penalty for tripping Alysson Edward ‹ 47' Aston Villa with a potentially dangerous attack. ‹ 46' The referee signals a free kick as Diogo Dalot from Manchester United trips Boubacar Kamara
- GW10 AG v Aston Villa 53' Leon Goretzka (assist Nicolas Jackson): G O O O A A A L - Leon Goretzka from Aston Villa taps the ball in with the left! An easy finish for Leon Goretzka · before: 53' Oooh... that was a sitter! Nicolas Jackson should have scored from that position ‹ 53' Nicolas Jackson goes for goal, but his effort was never close to hitting the target. ‹ 53' Leny Yoro could cost his team a goal after a defensive blunder.
- GW10 FOR v Aston Villa 90+2' Joshua Zirkzee (assist Patrick Dorgu): G O O O A A A L - Joshua Zirkzee scores with the left foot! · before: 90+2' The cross by Patrick Dorgu from Manchester United successfully finds a teammate in the bo ‹ 90+1' The referee signals a free kick as Taylor Harwood-Bellis from Aston Villa trips Ayden Hea ‹ 90+1' Ayden Heaven makes the tackle and wins possession for his team
- GW10 FOR v Aston Villa 90+6' Patrick Dorgu (assist Bruno Fernandes): G O O O A A A L - Patrick Dorgu from Manchester United heads the ball home! · before: 90+6' Bruno Fernandes from Manchester United swings in the corner from the left. ‹ 90+6' Taylor Harwood-Bellis relieves the pressure with a clearance ‹ 90+6' A chance presents itself to Mason Mount from Manchester United but his header goes wide
- GW11 AG v Liverpool FC 10' Dominik Szoboszlai: — no commentary line — · before: 8' Alexander Isak (Liverpool) wins a free kick in the attacking half. ‹ 8' Foul by Leny Yoro (Manchester United). ‹ 8' Leny Yoro (Manchester United) is shown the red card.
- GW11 AG v Liverpool FC 13' Florian Wirtz (assist Rio Ngumoha): — no commentary line — · before: 12' Attempt missed. Kobbie Mainoo (Manchester United) right footed shot from outside the box mi ‹ 10' Goal! Liverpool 1, Manchester United 0. Dominik Szoboszlai (Liverpool) from a free kick wit ‹ 8' Alexander Isak (Liverpool) wins a free kick in the attacking half.
- GW11 AG v Liverpool FC 66' Rio Ngumoha (assist Bradley Barcola): — no commentary line — · before: 65' Substitution, Manchester United. Mason Mount replaces Youri Tielemans. ‹ 65' Substitution, Manchester United. Noussair Mazraoui replaces Patrick Dorgu. ‹ 64' Attempt blocked. Rio Ngumoha (Liverpool) right footed shot from the left side of the box is
- GW11 AG v Liverpool FC 82' Victor Munoz (assist Florian Wirtz): — no commentary line — · before: 81' Corner, Liverpool. Conceded by Diogo Dalot. ‹ 79' Attempt missed. Joshua Zirkzee (Manchester United) header from the centre of the box misses ‹ 79' Attempt saved. Bruno Fernandes (Manchester United) right footed shot from outside the box i
- GW12 AG v Brentford 19' Callum Wilson (assist Dango Ouattara): — no commentary line — · before: 18' Attempt missed. Patrick Dorgu (Manchester United) header from the left side of the six yard ‹ 15' Dangerous play by Jaidon Anthony (Brentford). ‹ 15' Leny Yoro (Manchester United) wins a free kick in the defensive half.
- GW12 AG v Brentford 32' Callum Wilson (assist Dango Ouattara): — no commentary line — · before: 28' Attempt blocked. Bruno Fernandes (Manchester United) right footed shot from outside the box ‹ 28' Attempt blocked. Dango Ouattara (Brentford) left footed shot from the centre of the box is  ‹ 28' Sepp van den Berg (Brentford) wins a free kick on the right wing.
- GW12 AG v Brentford 82' Kristoffer Ajer (assist Dango Ouattara): — no commentary line — · before: 81' Attempt blocked. Keane Lewis-Potter (Brentford) right footed shot from the left side of the ‹ 81' Corner, Brentford. Conceded by Leny Yoro. ‹ 80' Attempt saved. Shea Lacey (Manchester United) left footed shot from the right side of the b
- GW12 AG v Brentford 90+1' Kevin Schade (assist Michael Kayode): — no commentary line — · before: 90' Foul by Mathias Jensen (Brentford). ‹ 90' Shea Lacey (Manchester United) wins a free kick in the defensive half. ‹ 90' Attempt blocked. Matheus Cunha (Manchester United) right footed shot from the centre of the

### Goals conceded — culpability (FX-59: SofaScore error flags [CONFIRMED] + LiveScore phrases [DERIVED]; reports remain the third source; last 6 league matches)
- GW7 A v Leeds United 51' Dominic Calvert-Lewin: no structured culprit — reports only
  · GW7 other flags: Noussair Mazraoui clearanceOffLine 1
- GW8 H v Bournemouth 38' Rayan: no structured culprit — reports only
- GW8 H v Bournemouth 43' Marcus Tavernier: no structured culprit — reports only
- GW8 H v Bournemouth 71' Evanilson: no structured culprit — reports only
  · GW8 error leading to a goal (SofaScore, match level — 3 conceded, the goal is not identified): Senne Lammens, Leny Yoro [CONFIRMED — SofaScore error flag]
- GW9 A v Chelsea 50' Morgan Rogers: no structured culprit — reports only
- GW9 A v Chelsea 64' Cole Palmer [pen]: Lisandro Martínez conceded the penalty [CONFIRMED — SofaScore]
  · GW9 other flags: Harry Maguire errorLeadToAShot 1; Joshua Zirkzee errorLeadToAShot 1
- GW10 H v Aston Villa 1' Alysson: no structured culprit — reports only
- GW10 H v Aston Villa 4' Nicolas Jackson: no structured culprit — reports only
- GW10 H v Aston Villa 48' John McGinn [pen]: Diogo Dalot conceded the penalty [CONFIRMED — SofaScore]
- GW10 H v Aston Villa 53' Leon Goretzka: no structured culprit — reports only
  · GW10 error leading to a goal (SofaScore, match level — 4 conceded, the goal is not identified): Leny Yoro [CONFIRMED — SofaScore error flag]
  · GW10 other flags: Harry Maguire lastManTackle 1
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

**Corners (E10 data layer):** observed takers GW1–12 [CONFIRMED — LiveScore Block L, 70 corners; side L/R as LiveScore records it; foot from SofaScore]: Bruno Fernandes 32 (26L/6R, 11 short, right foot); Bryan Mbeumo 22 (0L/22R, 3 short, left foot); Amad Diallo 5 (1L/4R, 1 short, left foot); Mason Mount 5 (3L/2R, right foot). First contact on corners that ended in a shot (Understat) — for: Diogo Dalot 4 (1 headed), Lisandro Martínez 4, Harry Maguire 3 (3 headed), Kobbie Mainoo 3, Matheus Cunha 2 (2 headed) · against (who beat them): Dara O&#039;Shea 1 (1 headed), Tarik Muharemovic 1 (1 headed), Rayan 1 (1 headed), Oliver McBurnie 1, Semi Ajayi 1 — 1 goal. Swing (in/out) is not derivable from foot and side (test failed 3 Oct) — report/video item.

**Shape from average positions (E10 data layer, SofaScore, starters; in and out of possession mixed — x 0 = own goal line, 100 = opponent's) [DERIVED]:** back line 41.1 (rank 7 of 20, 1 = highest line) · block length 20.2 (rank 6, 1 = most compact) · width 65.4. Per match: GW7 A v Leeds United 4-2-3-1: back line 36, front 56, length 19, width 67 (39% poss); GW8 H v Bournemouth 4-2-3-1: back line 40, front 58, length 18, width 67 (63% poss); GW9 A v Chelsea 4-2-3-1: back line 37, front 55, length 18, width 54 (42% poss); GW10 H v Aston Villa 4-2-3-1: back line 44, front 69, length 25, width 66 (56% poss); GW11 A v Liverpool FC 4-2-3-1: back line 31, front 50, length 18, width 69 (37% poss); GW12 H v Brentford 4-2-3-1: back line 42, front 62, length 20, width 61 (59% poss). A back line that drops 8+ below the club's average marks a deep block that day; formation = SofaScore line-up.

**Plan B v a low block (E10 data layer) [DERIVED]:** 1 league match(es) v LB-coded sides — xG 4.77/match and 3.0 pts/match v 1.44 and 0.5 against the rest → **works — chance creation holds up** (threshold: xG v LB at least 90% of the rest). GW2 H v Ipswich Town 5–2, xG 4.77, box shots 19, poss 60%. Opponent codes are this week's Used codes, not the code at the time.

### Set pieces observed (D5, Understat shots, GWs 1, 2, 3, 4, 5, 6, 7, 8; counts = shots created, ≥2 is the signal, 1 can be a flick-on)
- Corner takers (assisted corner shots): **Fernandes 6, Rashford 3, Mbeumo 2** · FPL editorial order: B.Fernandes #1, Mount #2, Mbeumo #3
- Direct free-kick shooters: **Rashford 2, Fernandes 1** · FPL order: B.Fernandes #1, Mbeumo #2, Rashford #3
- Penalties taken: **Fernandes 1** · FPL order: B.Fernandes #1, Mbeumo #2, Tielemans #3
- Set-piece deliverers (assisted 'SetPiece' shots): **Fernandes 2, Dorgu 1**
- Corner targets (headed shots from corners): **Maguire 3, Cunha 2, Heaven 1, Dalot 1** · corner shots 31

**Through-ball suppliers (Block P, PL/Opta, season):** Bruno Fernandes 8 (0.73/90, percentile 97, 990 min); Youri Tielemans 6 (0.67/90, percentile 96, 806 min); Matheus Cunha 4 (0.46/90, percentile 88, 778 min); Mason Mount 1 (0.46/90, percentile 88, 196 min); Joshua Zirkzee 1 (0.46/90, percentile 88, 197 min); Kobbie Mainoo 3 (0.36/90, percentile 83, 746 min); Andrey Santos 1 (0.27/90, percentile 76, 332 min) · club total 28 attempted. Top quartile = percentile 75+ of through balls attempted per 90 among 345 players with 180+ min — the supply half of the offside-trap pairing (`context-factors.md`).

**Pressing & territory (C13, PitchAPI):** GW1: PPDA 11.72, field tilt 81.2, possession 71.8%, box entries 20, direct speed 2.3, SCA 41; GW2: PPDA 7.76, field tilt 66.3, possession 59.6%, box entries 20, direct speed 1.99, SCA 62; GW3: PPDA 14, field tilt 40.8, possession 54.2%, box entries 15, direct speed 1.65, SCA 26; GW4: PPDA 7.26, field tilt 70.2, possession 55%, box entries 17, direct speed 2.57, SCA 29; GW5: PPDA 17.33, field tilt 71.7, possession 57.5%, box entries 19, direct speed 1.72, SCA 57; GW6: PPDA 7.7, field tilt 46.1, possession 49.6%, box entries 13, direct speed 2.97, SCA 23; GW7: PPDA 17.23, field tilt 40.1, possession 38.9%, box entries 9, direct speed 2.8, SCA 26; GW8: PPDA 10.21, field tilt 63.2, possession 62.2%, box entries 10, direct speed 2.35, SCA 32; GW9: PPDA 13.97, field tilt 37.6, possession 41.4%, box entries 12, direct speed 3.08, SCA 21; GW10: PPDA 7.09, field tilt 72.3, possession 55.9%, box entries 22, direct speed 2.82, SCA 49; GW11: PPDA 16.7, field tilt 15, possession 36.5%, box entries 5, direct speed 2.86, SCA 19; GW12: PPDA 7.76, field tilt 64.4, possession 58.9%, box entries 16, direct speed 2.48, SCA 48

**Zone 14 (C13, SofaScore heat-map points, 12 league matches):** for 39.0/match (rank 4 of 20) · conceded 31.0/match (rank 9 — 1 = concedes the most, a vulnerability for opposing creators) [heat-map points, not Opta touches]
**Deep completions (Understat, team, 8 matches):** for 9.2/match · allowed 4.2/match · PPDA 12.5. Per match for/allowed: GW3 7/7; GW4 12/2; GW5 15/5; GW6 8/9; GW7 4/5; GW8 6/2 [Understat model; per-player deep completions have no free source]

### Starter baseline (C5) — 4-2-3-1, 10 league matches, weights last-3 ×3 / older ×1
- GK: Senne Lammens (16, 3/3)
- DEF: Diogo Dalot (15, 3/3), Leny Yoro (13, 3/3), Lisandro Martínez (12, 2/3), Patrick Dorgu (7, 2/3)
- MID: Youri Tielemans (15, 3/3), Bruno Fernandes (15, 3/3), Kobbie Mainoo (13, 3/3), Bryan Mbeumo (13, 2/3), Amad Diallo (10, 2/3)
- FWD: Matheus Cunha (11, 2/3)
- Contested slots: none · Excluded (FPL flag): Harry Maguire — Suspended until 5 Dec
- Absent last match (E12, SofaScore list): Yoro (ban (red)), Šeško (Leg Injury), Baleba (Hamstring Injury), Ugarte (Cruciate Ligament Injury)
- Substitutions this season (C3): GW10 66' Youri Tielemans→Mason Mount CHASING; GW10 46' Harry Maguire→Ayden Heaven INJURY [ONE SOURCE: LiveScore 'knock'; SofaScore marked it regular; FPL now flags s — Suspended until 5 Dec]; GW11 87' Kobbie Mainoo→Andrey Santos LATE; GW11 65' Patrick Dorgu→Noussair Mazraoui CHASING; GW11 65' Youri Tielemans→Mason Mount CHASING; GW11 46' Matheus Cunha→Joshua Zirkzee HALF-TIME; GW11 22' Bryan Mbeumo→Harry Maguire HALF-TIME; GW12 83' Youri Tielemans→Mason Mount CHASING; GW12 70' Patrick Dorgu→Shea Lacey CHASING; GW12 63' Joshua Zirkzee→Matheus Cunha CHASING; GW12 46' Amad Diallo→Bryan Mbeumo HALF-TIME; GW12 46' Lisandro Martínez→Luke Shaw HALF-TIME

### First-choice players and absences (F14) — generated 2026-12-01 07:47 UTC
First choice = starter baseline (GK, 2 centre-backs — defenders whose median heat-map y sits in 25–75), the top 2 by league xGI, and the primary takers. Absent = FPL status i/s/u/n or chance ≤ 25%. COVER = next available in the same role. The effect column is the I-adj the PRE run applies to **this club's opponents** (`selection-model.md`).
| Role | Player | Evidence | Availability | FPL status / news | COVER | I-adj when absent |
|---|---|---|---|---|---|---|
| GK | Senne Lammens | start weight 16 | OK | a | — | — |
| CB | Harry Maguire | start weight 13 | **OUT** | s 0% — Suspended until 5 Dec | Matthijs de Ligt | +0.5 to attackers facing them (cap +1.0); −0.5 to this club's own defenders |
| CB | Lisandro Martínez | start weight 12 | OK | a 100% | Matthijs de Ligt | — |
| xGI #1 | Bruno Fernandes | xGI 7.14 | OK | a 100% | Matheus Cunha | — |
| xGI #2 | Bryan Mbeumo | xGI 6.60 | OK | a | Matheus Cunha | — |
| Penalties #1 (FPL) | B.Fernandes | FPL order | OK | a 100% | Mbeumo | — |
| Direct FK #1 (FPL) | B.Fernandes | FPL order | OK | a 100% | Mbeumo | — |
| Corners (observed) | Bruno Fernandes | 32 corners taken | OK | a 100% | Bryan Mbeumo | — |
**Back-fill — first-choice players who did not start (current first-choice set; reason from the SofaScore missing list):** GW1 A Hull City: Lisandro Martínez (did not start) · GW2 H Ipswich Town: all started · GW3 A Everton: all started · GW4 H Manchester City: all started · GW5 A Fulham: all started · GW6 H Tottenham Hotspur: all started · GW7 A Leeds United: all started · GW8 H Bournemouth: Lisandro Martínez (did not start), Bruno Fernandes (did not start) · GW9 A Chelsea: all started · GW10 H Aston Villa: Lisandro Martínez (ban (cards)) · GW11 A Liverpool FC: Harry Maguire (did not start) · GW12 H Brentford: Bryan Mbeumo (did not start)

### Next fixtures (all competitions)
- Wed 02 Dec 20:15 UTC · Premier League R13 · A v Newcastle United
- Sat 05 Dec 15:00 UTC · Premier League R14 · H v Coventry City
- Tue 08 Dec 20:00 UTC · UEFA Champions League R6 · H v RB Leipzig
- Sun 13 Dec 19:00 UTC · Premier League R15 · A v Crystal Palace
- Sun 20 Dec 16:30 UTC · Premier League R16 · A v Arsenal
- Sun 27 Dec 16:30 UTC · Premier League R17 · H v Nottingham Forest

### FPL availability flags (players with league minutes this season)
Baleba — Hamstring injury - Expected back 1 Feb (0%); Maguire — Suspended until 5 Dec (0%); Mazraoui — Illness - 50% chance of playing (50%); Rashford — Hip injury - Unknown return date (0%); Šeško — Shin injury - Unknown return date (0%)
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
### Corner takers observed (LiveScore Block L)
- Bruno Fernandes: 32 corners (26 left, 6 right, 11 short)
- Bryan Mbeumo: 22 corners (0 left, 22 right, 3 short)
- Amad Diallo: 5 corners (1 left, 4 right, 1 short)
- Mason Mount: 5 corners (3 left, 2 right)
- Matheus Cunha: 4 corners (4 left, 0 right)
- Shea Lacey: 1 corners (0 left, 1 right)
- Youri Tielemans: 1 corners (0 left, 1 right, 1 short)
