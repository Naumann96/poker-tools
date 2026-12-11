# Poker-Strategie-Referenz fuer MTT-Hand-Analyse

> Diese Datei dient als Kontext fuer KI-Agents, die GGPoker-MTT-Haende analysieren und bewerten.
> Alle Ranges und Zahlen basieren auf gaengiger Turnier-Theorie (Nash-Equilibrium, ICM-Modelle,
> Chip-EV-Berechnungen). Sie sind Richtwerte -- kein Ersatz fuer Solver-Ergebnisse, aber eine
> solide Grundlage fuer die Bewertung von Spielerentscheidungen.

---

## 1. Push/Fold-Ranges nach Position und Stacksize (5--25 BB)

### Grundprinzip

Bei Stacks unter ~15 BB ist Open-Shove (All-In als erste Aktion) die Standard-Spielweise.
Zwischen 15--25 BB gibt es eine Uebergangszone, in der sowohl Raise/Fold als auch Shove
vertretbar sein koennen. Die Ranges unten gelten fuer **9-handed, ohne Antes**, als
Ausgangs-Referenz. Abschnitt 1.8 erklaert die Antes-Anpassung.

### 1.1 UTG (Under the Gun)

| Stacksize | Shove-Range |
|-----------|-------------|
| 5 BB | 22+, A2s+, A7o+, K9s+, KTo+, QTs+, JTs |
| 8 BB | 22+, A2s+, A9o+, KTs+, KJo+, QTs+, JTs |
| 10 BB | 44+, A2s+, ATo+, KTs+, KJo+, QJs |
| 12 BB | 55+, A7s+, ATo+, KTs+, KQo, QJs |
| 15 BB | 77+, A9s+, AJo+, KQs |
| 20 BB | 88+, ATs+, AQo+, KQs |
| 25 BB | 99+, AJs+, AQo+, KQs |

> Ab 20+ BB ist Open-Raise auf 2--2.3 BB oft besser als Shove. Die Range oben zeigt
> die Haende, mit denen man All-In gehen kann, wenn man sich fuer Shove entscheidet.

### 1.2 UTG+1 (UTG1)

| Stacksize | Shove-Range |
|-----------|-------------|
| 5 BB | 22+, A2s+, A5o+, K8s+, K9o+, Q9s+, QTo+, J9s+, JTo, T9s |
| 8 BB | 22+, A2s+, A8o+, K9s+, KTo+, QTs+, JTs |
| 10 BB | 33+, A2s+, A9o+, KTs+, KJo+, QTs+, JTs |
| 12 BB | 55+, A5s+, ATo+, KTs+, KJo+, QJs |
| 15 BB | 66+, A8s+, ATo+, KJs+, KQo |
| 20 BB | 88+, ATs+, AJo+, KQs |
| 25 BB | 88+, ATs+, AQo+, KQs |

### 1.3 MP (Middle Position)

| Stacksize | Shove-Range |
|-----------|-------------|
| 5 BB | 22+, A2s+, A3o+, K6s+, K9o+, Q8s+, Q9o+, J8s+, J9o+, T8s+, T9o, 98s, 87s |
| 8 BB | 22+, A2s+, A7o+, K8s+, KTo+, Q9s+, QTo+, J9s+, JTo, T9s |
| 10 BB | 22+, A2s+, A8o+, K9s+, KTo+, QTs+, QJo, JTs |
| 12 BB | 44+, A3s+, A9o+, KTs+, KJo+, QTs+, JTs |
| 15 BB | 55+, A7s+, ATo+, KJs+, KQo, QJs |
| 20 BB | 77+, A9s+, AJo+, KQs, KJs |
| 25 BB | 88+, ATs+, AJo+, KQs |

### 1.4 HJ (Hijack)

| Stacksize | Shove-Range |
|-----------|-------------|
| 5 BB | 22+, A2s+, A2o+, K2s+, K7o+, Q5s+, Q8o+, J7s+, J9o+, T7s+, T9o, 97s+, 87s, 76s |
| 8 BB | 22+, A2s+, A3o+, K5s+, K9o+, Q8s+, Q9o+, J8s+, JTo, T8s+, 98s |
| 10 BB | 22+, A2s+, A5o+, K7s+, K9o+, Q9s+, QTo+, J9s+, JTo, T9s, 98s |
| 12 BB | 33+, A2s+, A8o+, K9s+, KTo+, Q9s+, QTo+, J9s+, JTo, T9s |
| 15 BB | 44+, A5s+, A9o+, KTs+, KJo+, QTs+, JTs |
| 20 BB | 66+, A8s+, ATo+, KJs+, KQo, QJs |
| 25 BB | 77+, A9s+, AJo+, KQs, KJs |

### 1.5 CO (Cutoff)

| Stacksize | Shove-Range |
|-----------|-------------|
| 5 BB | 22+, A2s+, A2o+, K2s+, K3o+, Q2s+, Q7o+, J5s+, J8o+, T6s+, T8o+, 96s+, 86s+, 75s+, 65s, 54s |
| 8 BB | 22+, A2s+, A2o+, K2s+, K7o+, Q5s+, Q8o+, J7s+, J9o+, T7s+, T9o, 97s+, 87s, 76s |
| 10 BB | 22+, A2s+, A2o+, K4s+, K8o+, Q7s+, Q9o+, J8s+, J9o+, T8s+, T9o, 97s+, 87s |
| 12 BB | 22+, A2s+, A3o+, K6s+, K9o+, Q8s+, QTo+, J8s+, JTo, T8s+, 98s, 87s |
| 15 BB | 33+, A2s+, A7o+, K8s+, KTo+, Q9s+, QTo+, J9s+, JTo, T9s, 98s |
| 20 BB | 55+, A5s+, A9o+, KTs+, KJo+, QTs+, QJo, JTs, T9s |
| 25 BB | 66+, A7s+, ATo+, KTs+, KJo+, QTs+, JTs |

### 1.6 BTN (Button)

| Stacksize | Shove-Range |
|-----------|-------------|
| 5 BB | Nahezu jede Hand (~80%+). Nur die schlechtesten Offsuit-Kombinationen wie 72o, 83o, 93o, 82o folden. |
| 8 BB | 22+, A2s+, A2o+, K2s+, K2o+, Q2s+, Q5o+, J4s+, J7o+, T5s+, T7o+, 95s+, 97o, 85s+, 86o+, 74s+, 64s+, 54s |
| 10 BB | 22+, A2s+, A2o+, K2s+, K4o+, Q3s+, Q7o+, J5s+, J8o+, T6s+, T8o+, 96s+, 86s+, 75s+, 65s, 54s |
| 12 BB | 22+, A2s+, A2o+, K2s+, K6o+, Q5s+, Q8o+, J7s+, J9o+, T7s+, T9o, 96s+, 86s+, 76s, 65s |
| 15 BB | 22+, A2s+, A2o+, K3s+, K7o+, Q6s+, Q9o+, J7s+, J9o+, T7s+, T9o, 97s+, 87s, 76s |
| 20 BB | 33+, A2s+, A5o+, K6s+, K9o+, Q8s+, QTo+, J8s+, JTo, T8s+, 98s, 87s |
| 25 BB | 55+, A3s+, A8o+, K8s+, KTo+, Q9s+, QTo+, J9s+, JTo, T9s, 98s |

### 1.7 SB (Small Blind)

Der SB shoved gegen den BB. Die Ranges sind sehr breit, da nur ein Spieler noch agieren kann.

| Stacksize | Shove-Range |
|-----------|-------------|
| 5 BB | Nahezu 100% aller Haende. Nur absolute Muell-Haende (32o, 42o) ggf. folden. |
| 8 BB | ~70--80% aller Haende. Folde nur die schlechtesten unconnected Offsuit-Haende. |
| 10 BB | 22+, A2s+, A2o+, K2s+, K2o+, Q2s+, Q4o+, J3s+, J7o+, T5s+, T7o+, 95s+, 97o, 85s+, 74s+, 64s+, 54s |
| 12 BB | 22+, A2s+, A2o+, K2s+, K3o+, Q3s+, Q6o+, J5s+, J8o+, T6s+, T8o+, 96s+, 86s+, 75s+, 65s, 54s |
| 15 BB | 22+, A2s+, A2o+, K2s+, K5o+, Q5s+, Q8o+, J7s+, J9o+, T7s+, T9o, 96s+, 86s+, 76s, 65s |
| 20 BB | 22+, A2s+, A3o+, K4s+, K8o+, Q7s+, Q9o+, J8s+, J9o+, T8s+, T9o, 97s+, 87s, 76s |
| 25 BB | 22+, A2s+, A5o+, K7s+, K9o+, Q8s+, QTo+, J8s+, JTo, T8s+, 98s, 87s |

### 1.8 Antes-Anpassung

GGPoker nutzt haeufig das **Ante-Modell mit Big Blind Ante**. Dies vergroessert den Pot
preflop um ca. 1 BB zusaetzlich.

**Faustregel:** Mit Antes werden alle Ranges um ca. **10--15% breiter**.

Konkret bedeutet das:
- **5--8 BB:** Ranges erweitern sich am staerksten (~15%), weil der relative Pot-Anteil
  der Antes am groessten ist.
- **10--15 BB:** ~12% breitere Ranges.
- **20--25 BB:** ~8--10% breitere Ranges (Antes sind relativ zum Stack weniger relevant).

Beispiel UTG 10 BB ohne Antes: `44+, A2s+, ATo+, KTs+, KJo+, QJs`
Beispiel UTG 10 BB mit Antes: `33+, A2s+, A9o+, K9s+, KTo+, QTs+, JTs`

### 1.9 BB-Calling-Range gegen Shoves

Der Big Blind muss gegen Shoves mit guter Pot Odds callen. Die benoetigte Equity sinkt,
je breiter die Shove-Range des Gegners ist.

**BB-Calling-Range gegen Shoves (10 BB effektiv, mit Antes):**

| Shove-Position | BB-Calling-Range |
|----------------|------------------|
| UTG (tight) | 99+, AQs+, AKo |
| UTG1 | 88+, AJs+, AQo+, KQs |
| MP | 77+, ATs+, AJo+, KQs |
| HJ | 66+, A8s+, ATo+, KJs+, KQo, QJs |
| CO | 55+, A5s+, A8o+, KTs+, KJo+, QTs+, JTs |
| BTN | 33+, A2s+, A5o+, K8s+, KTo+, Q9s+, QTo+, J9s+, JTo, T9s |
| SB | 22+, A2s+, A3o+, K5s+, K9o+, Q8s+, QTo+, J8s+, JTo, T8s+, 98s |

**BB-Calling-Range gegen Shoves (15 BB effektiv, mit Antes):**

| Shove-Position | BB-Calling-Range |
|----------------|------------------|
| UTG (tight) | TT+, AQs+, AKo |
| UTG1 | 99+, AJs+, AKo |
| MP | 88+, ATs+, AQo+, KQs |
| HJ | 77+, A9s+, AJo+, KQs, KJs |
| CO | 66+, A7s+, ATo+, KTs+, KJo+, QJs |
| BTN | 44+, A3s+, A8o+, K9s+, KTo+, Q9s+, QTo+, J9s+, JTo, T9s |
| SB | 33+, A2s+, A5o+, K7s+, KTo+, Q9s+, QTo+, J9s+, JTo, T8s+, 98s |

**BB-Calling-Range gegen Shoves (20 BB effektiv, mit Antes):**

| Shove-Position | BB-Calling-Range |
|----------------|------------------|
| UTG (tight) | JJ+, AKs, AKo |
| MP | TT+, AQs+, AKo |
| HJ | 99+, AJs+, AQo+, KQs |
| CO | 77+, A9s+, AJo+, KQs, KJs |
| BTN | 55+, A5s+, A9o+, KTs+, KJo+, QTs+, JTs |
| SB | 44+, A3s+, A7o+, K8s+, KTo+, Q9s+, QTo+, J9s+, JTo, T9s |

---

## 2. 3-Bet/4-Bet-Strategie bei 10--25 BB

### 2.1 Reshove-Ranges aus BB gegen Opens

Wenn ein Spieler auf 2--2.5 BB raist und du im BB sitzt, ist ein Reshove (All-In) mit
bestimmten Haenden profitabel. Die Range haengt von der Open-Position und deinem Stack ab.

**BB Reshove-Range bei 15 BB (gegen 2.2x Open):**

| Open von | BB Reshove-Range |
|----------|-----------------|
| UTG | QQ+, AKs, AKo (sehr tight, da UTG-Range stark) |
| MP | TT+, AQs+, AKo |
| HJ | 88+, AJs+, AQo+, KQs |
| CO | 66+, A8s+, ATo+, KTs+, KJo+, QJs, JTs |
| BTN | 44+, A2s+, A7o+, K9s+, KTo+, Q9s+, QTo+, J9s+, JTo, T8s+, 98s |

**BB Reshove-Range bei 20 BB (gegen 2.2x Open):**

| Open von | BB Reshove-Range |
|----------|-----------------|
| UTG | KK+, AKs (nur Premium) |
| MP | QQ+, AKs, AKo |
| HJ | TT+, AQs+, AKo |
| CO | 88+, ATs+, AJo+, KQs |
| BTN | 55+, A7s+, ATo+, KTs+, KJo+, QTs+, JTs |

**SB Reshove-Range bei 15 BB (gegen 2.2x Open):**

| Open von | SB Reshove-Range |
|----------|-----------------|
| UTG | QQ+, AKs |
| MP | JJ+, AKs, AKo |
| HJ | TT+, AQs+, AKo |
| CO | 77+, ATs+, AJo+, KQs |
| BTN | 55+, A5s+, A9o+, KTs+, KJo+, QTs+, QJo, JTs, T9s |

### 2.2 Raise/Fold vs. Shove-Threshold

Die entscheidende Frage: Ab wann lohnt sich ein Open-Raise mit Fold-Option
gegenueber einem direkten Shove?

| Stacksize | Empfehlung |
|-----------|------------|
| ≤10 BB | **Immer Shove oder Fold.** Ein Min-Raise bindet ~20% des Stacks, Fold-Equity geht verloren. |
| 11--13 BB | **Grauzone.** Shove ist meist sicherer. Raise/Fold nur mit sehr starker Hand (um Action zu bekommen) oder aus Late Position mit sehr schwacher Opposition. |
| 14--17 BB | **Raise/Fold wird sinnvoll** fuer die staerkeren Teile der Range. Premium-Haende (TT+, AQ+) koennen raise/call spielen, der Rest raise/fold oder shove. |
| 18--25 BB | **Standard Open-Raise.** Shove nur noch mit Haenden, die zu stark zum Folden, aber zu schwach zum Raise/Call sind (z.B. A9s, KJs, 77). |

**Wichtig:** Ein Min-Raise bei 10 BB und dann Fold auf einen Reshove ist fast immer ein Fehler.
Man riskiert 2 BB, um 1.5 BB zu gewinnen, und verliert die Fold-Equity, die ein Shove haette.

### 2.3 4-Bet-Shove-Kandidaten (Blocker-Effekte)

Bei 18--25 BB, wenn jemand 3-bettet, sind folgende Haende gute 4-Bet-Shove-Kandidaten:

**Immer 4-Bet-Shove (Value):**
- AA, KK, QQ, AKs, AKo

**Gute 4-Bet-Shove-Bluffs (Blocker):**
- **A5s, A4s, A3s, A2s** -- Blocken Aces, haben Suited-Equity, dominieren keine Calling-Range
- **ATo, AJo** -- Blocken Aces, aber oft dominated wenn gecallt (eher marginal)
- **K5s, K4s** -- Blocken Kings, Suited-Equity

**Warum Blocker wichtig sind:**
- Wenn du ein Ass haeltst, hat der Gegner 50% weniger Kombinationen von AA und AK.
- Ein Ass als Blocker reduziert die Wahrscheinlichkeit, gegen die staerksten Haende zu laufen.
- Suited Low-Aces sind ideal: Blocker-Effekt + Flush-Equity + keine Reverse-Implied-Odds.

**Schlechte 4-Bet-Shove-Kandidaten:**
- KQo, KJo (zu viel Equity zum Bluff-Shoven, blockieren nicht genug)
- Kleine Paare 22--66 (blocken nichts Relevantes, keine Fold-Equity-Improvement)

### 2.4 Cold-Call vs. Squeeze-Spots

**Cold-Call (jemand hat geraist, du callst):**
- Nur mit Haenden, die zu stark zum Folden, aber nicht stark genug zum 3-Betten sind.
- Typisch bei 20--25 BB: 66--99, ATs--AJs, KQs, QJs, JTs -- Haende mit guter Playability.
- **Achtung:** Cold-Calls bei Stacks unter 15 BB sind fast nie korrekt. Shove oder Fold.

**Squeeze (jemand raist, jemand callt, du 3-bettest/shovest):**
- Der Caller hat eine gecappte Range (haette sonst selbst 3-gebettet).
- Squeeze-Shove-Range bei 15--20 BB aus BB: `77+, A9s+, ATo+, KTs+, KJo+, QJs`
- Squeeze-Shove-Range bei 15--20 BB aus SB: `88+, ATs+, AJo+, KQs`
- Der Dead Money des Callers macht Squeezes sehr profitabel.

---

## 3. ICM-Strategie

### 3.1 Wie ICM die Ranges an der Bubble veraendert

**ICM (Independent Chip Model)** bewertet Chips nicht linear. Der erste Chip ist mehr wert
als der letzte. Das bedeutet: **Elimination Risk ist teurer als Chip-Gain wertvoll.**

**Konkretes Beispiel -- 45-Spieler-MTT, 6 Spieler uebrig, 5 bekommen Geld:**

Situation: Du hast 15 BB am BTN, Blinds 1000/2000. Stacks am Tisch:
- Chip Leader: 40 BB
- Spieler 2: 25 BB
- Spieler 3: 20 BB
- Du: 15 BB
- Spieler 5: 8 BB (Short Stack)
- Spieler 6: 5 BB (Kuerzester Stack)

**Chip-EV-Shove vom BTN:** `22+, A2s+, A5o+, K7s+, K9o+, Q8s+, QTo+, J8s+, JTo, T8s+, 98s`

**ICM-angepasster Shove vom BTN:** `77+, ATs+, AJo+, KQs`

**Warum?** Du bist nicht der kuerzeste Stack. Wenn du foldest und die 5-BB- oder 8-BB-Stacks
busten, bist du im Geld. Ein unnoetig riskanter Shove kann dich eliminieren, waehrend
Warten fast garantiert Preisgeld bringt.

**Faustregeln fuer die Bubble:**
- **Big Stack (>30 BB):** Kann aggressiver spielen, da Elimination kein Risiko ist. Raise-Range ~10--15% breiter als normal.
- **Medium Stack (15--25 BB):** Deutlich tighter spielen (~30--50% Range-Reduktion). Vermeide marginale Spots.
- **Short Stack (8--14 BB):** Paradox -- muss etwas tighter sein als Chip-EV, aber darf nicht komplett aufhoeren zu spielen. Waehle Spots sorgfaeltig.
- **Kuerzester Stack (<8 BB):** ICM-Druck ist am geringsten, da du sowieso bald All-In musst. Spiele naeher an Chip-EV.

### 3.2 Final Table ICM-Anpassungen

Am Final Table gibt es bei jedem Bust-Out einen Pay Jump. Je naeher am Sieg, desto groesser
die Spruenge.

**Big Stack am Final Table:**
- Druck auf Medium Stacks ausueben (die haben am meisten zu verlieren).
- 3-Bet Light gegen Medium Stacks, die sich nicht leisten koennen, All-In zu gehen.
- Gegen andere Big Stacks: Vorsichtiger, da ein Double-Up des Gegners den eigenen Stack halbiert.

**Short Stack am Final Table:**
- Suche nach dem besten Spot fuer einen Double-Up.
- Vermeide Konfrontation mit dem Chip Leader (der kann dich eliminieren).
- Shove eher gegen Medium Stacks (die callen tighter wegen ICM).
- Jedes Ueberleben eines weiteren Bust-Outs steigert den Profit.

**Typische ICM-Range-Anpassungen am 9-handed Final Table:**

| Situation | Anpassung gegenueber Chip-EV |
|-----------|------------------------------|
| Chip Leader open-raist | Caller muessen ~15--20% tighter sein |
| Medium Stack vs. Medium Stack | Beide ~20--30% tighter |
| Short Stack shoved | Caller muessen ICM-Call beruecksichtigen -- nur die staerksten Haende |
| Heads-Up (2 Spieler uebrig) | ICM ist irrelevant, zurueck zu Chip-EV |

### 3.3 Satellite-Strategie

In Satellites (z. B. 100 Spieler, Top 10 bekommen ein Ticket) zaehlt nur das Ueberleben.

**Grundprinzip:** Jeder Chip, den du verlierst, wiegt schwerer als jeder Chip, den du gewinnst.
Ein Ticket ist ein Ticket -- ob du als Chipleader oder mit 1 BB ueberlebst, ist egal.

**Konkrete Regeln:**
- **Genug Chips fuer das Ticket?** (z. B. du hast 30 BB, Durchschnitt fuer Ticket ist 15 BB):
  Spiele extrem tight. Nur AA, KK, ggf. QQ/AKs spielen. Alles andere folden.
- **Mittlerer Stack, Ticket nicht sicher:** Tight spielen, aber Short Stacks unter Druck setzen.
  Vermeide Konfrontation mit anderen Medium/Big Stacks.
- **Short Stack, Ticket in Gefahr:** Suche einen guten Spot zum Verdoppeln, aber nicht zu frueh
  verzweifeln. Manchmal reicht Folden, wenn genug andere Spieler kuerzer sind.
- **Chip-EV-Spiel ist in Satellites IMMER falsch.** Selbst profitabel aussehende Spots sind
  oft ICM-negativ.

### 3.4 Pay Jump-Beruecksichtigung

**Wann tighter spielen (grosse Pay Jumps bevorstehend):**
- Kurz vor dem Geld (Bubble) -- der Sprung von $0 auf Min-Cash ist riesig.
- Final Table Bubble (z. B. 10. Platz vs. 9. Platz bei Turnieren mit FT-Bonus).
- Spruenge am Final Table: 5. auf 4. Platz kann z. B. 20% mehr Preisgeld bedeuten.

**Wann aggressiver spielen:**
- Du bist Chipleader und andere Spieler kaempfen ums Ueberleben.
- Der naechste Pay Jump ist klein relativ zu deinem Stack.
- Heads-Up: Es gibt keinen ICM-Effekt mehr, spiele Chip-EV.

**Faustformel fuer Pay Jump-Relevanz:**

```
Pay-Jump-Faktor = (Naechster Platz Preisgeld - Aktueller Platz Preisgeld) / Dein Buy-In
```

- Faktor > 5: Sehr signifikant, deutlich tighter spielen.
- Faktor 2--5: Relevant, moderate Anpassung.
- Faktor < 2: Wenig relevant, nah an Chip-EV spielen.

---

## 4. Bounty/Progressive KO-Strategie

### 4.1 Wie Bounties die Ranges erweitern

Bei Progressive Knockout-Turnieren (PKO) erhaeltst du eine Belohnung, wenn du einen Spieler
eliminierst. Bei GGPoker-PKOs geht typischerweise 50% des Bounty sofort an dich, 50% erhoehen
dein eigenes Bounty.

**Grundprinzip:** Ein Bounty ist wie zusaetzliches Dead Money im Pot. Je wertvoller das Bounty,
desto breiter sollst du callen/shoven.

### 4.2 Bounty-Wert in BB umrechnen

**Faustformel:**

```
Bounty-Wert in BB = (Bounty-Betrag in $) / (Aktueller Big Blind in $-Aequivalent)
```

Fuer die Praxis bei GGPoker PKOs:

```
Effektiver Pot = Normaler Pot + (Gegner-Bounty * 0.5)
```

Nur 50%, weil die andere Haelfte dein eigenes Bounty erhoeht (indirekter Wert, aber nicht
sofort realisierbar).

**Beispiel:**
- Blinds 500/1000, dein Stack 15.000 (15 BB).
- Gegner shoved 12 BB. Pot nach deinem Call: 12 + 12 + 1.5 (Blinds) = 25.5 BB.
- Gegner hat ein Bounty von 8.000 Chips-Aequivalent (~8 BB).
- Effektiver Pot: 25.5 + 4 (50% des Bounty) = 29.5 BB.
- Du musst 12 BB callen fuer einen 29.5-BB-Pot.
- Benoetigte Equity: 12 / (12 + 29.5) = **28.9%** statt der normalen ~41%.

Das ist ein massiver Unterschied und erklaert, warum in PKOs viel breiter gecallt wird.

### 4.3 Covering vs. Covered

**Covering (du hast mehr Chips als der Gegner):**
- Du kannst den Bounty gewinnen --> breiter callen/shoven.
- Je wertvoller das Bounty, desto aggressiver.
- Dein eigenes Bounty ist nicht gefaehrdet.

**Covered (Gegner hat mehr Chips als du):**
- Du kannst sein Bounty NICHT gewinnen.
- Spiele naeher an normalen (Nicht-Bounty) Ranges.
- Dein Bounty ist gefaehrdet --> etwas tighter gegen den Covering-Spieler.

**Wichtig:** Viele Spieler machen den Fehler, auch breiter zu callen, wenn sie covered
sind. Das Bounty ist dann irrelevant fuer die eigene Calling-Range!

### 4.4 Typische Range-Anpassungen in PKOs

**Calling-Range-Erweiterung basierend auf Bounty-Groesse (du coverst):**

| Bounty relativ zum Pot | Range-Anpassung |
|------------------------|-----------------|
| Bounty < 25% des Pots | ~5% breitere Range |
| Bounty 25--50% des Pots | ~10% breitere Range |
| Bounty 50--100% des Pots | ~15--20% breitere Range |
| Bounty > 100% des Pots | ~25%+ breitere Range, fast jedes Paar/Ass callen |

**Beispiel: BB Call gegen BTN-Shove, 12 BB effektiv:**

Ohne Bounty: `33+, A2s+, A5o+, K8s+, KTo+, Q9s+, QTo+, J9s+, JTo, T9s`

Mit vollem Bounty (Bounty ~ 50% des Pots):
`22+, A2s+, A2o+, K4s+, K8o+, Q7s+, Q9o+, J7s+, J9o+, T7s+, T9o, 97s+, 87s, 76s`

### 4.5 Shove-Anpassungen in PKOs

Wenn du short bist und andere dich covern, werden sie breiter callen wegen deines Bounty.
Das bedeutet:
- Deine Shove-Range sollte etwas **tighter** sein (weniger Fold-Equity).
- Bevorzuge Haende mit guter Equity (Paare, Suited Connectors) ueber Haende, die von
  Fold-Equity leben (schwache Aces, K-high).

---

## 5. Postflop-Entscheidungen

### 5.1 C-Bet-Strategie

**1/3 Pot C-Bet (~33% Pot):**
- Auf trockenen, gepaarten Boards (z. B. K-7-7, A-8-3 rainbow).
- Auf Boards, die deine Range stark bevorzugen (z. B. A-K-x als Preflop-Raiser).
- Als Standardgroesse in 3-Bet-Poetten (du hast Range-Vorteil).
- Haeufig: 60--70% der Range c-betten.

**2/3 Pot C-Bet (~66% Pot):**
- Auf nassen, koordinierten Boards (z. B. 9-8-6 zwei Farben).
- Wenn du Value-Haende schuetzen willst (z. B. Overpair auf Draw-Heavy Board).
- In Single-Raised Pots Heads-Up als Standard-Value-Size.
- Selektiver: 40--50% der Range c-betten.

**Overbet (>75% Pot bis Pot-Size):**
- Auf Boards mit starker Polarisierung (du hast entweder Nuts oder nichts).
- Typisch am Turn/River mit Nut-Haenden (z. B. Set auf vollstaendigem Board).
- Gegen gecappte Ranges (Gegner hat keine Monster, du schon).
- Selten: Nur mit den staerksten 15--20% der Range + ausgewaehlte Bluffs.

**Keine C-Bet (Check):**
- Multiway Pots (3+ Spieler): C-Bet-Frequenz drastisch reduzieren (nur starke Haende).
- Wenn das Board den Caller-Range stark bevorzugt (z. B. 7-6-5 als UTG-Raiser gegen BB).
- Mit Haenden, die Showdown-Value haben, aber keine drei Streets fuer Value betten koennen.

### 5.2 Pot Odds / Benoetigte Equity

| Bet-Size (% vom Pot) | Benoetigte Equity zum Callen |
|-----------------------|------------------------------|
| 25% Pot | 16.7% |
| 33% Pot (1/3) | 20.0% |
| 40% Pot | 22.2% |
| 50% Pot (1/2) | 25.0% |
| 60% Pot | 27.3% |
| 66% Pot (2/3) | 28.6% |
| 75% Pot (3/4) | 30.0% |
| 100% Pot | 33.3% |
| 125% Pot | 35.7% |
| 150% Pot (1.5x) | 37.5% |
| 200% Pot (2x) | 40.0% |

**Schnelle Kopfrechnung:**

```
Benoetigte Equity = Bet-Size / (Bet-Size + Bet-Size + Pot)
                  = Bet / (2 * Bet + Pot)
```

### 5.3 Outs und Equity

| Draw | Outs | Equity Flop (Turn+River) | Equity Turn (nur River) |
|------|------|--------------------------|-------------------------|
| Backdoor Flush Draw | ~1.5 | ~6% | -- |
| Gutshot (Inside Straight Draw) | 4 | ~17% | ~9% |
| Two Overcards | 6 | ~24% | ~13% |
| Open-Ended Straight Draw (OESD) | 8 | ~32% | ~17% |
| Flush Draw | 9 | ~36% | ~19% |
| Flush Draw + Gutshot | 12 | ~45% | ~26% |
| Flush Draw + OESD | 15 | ~54% | ~33% |
| Flush Draw + Pair | 14 | ~51% | ~30% |

**Schnelle Faustregel (Rule of 2 and 4):**
- **Flop (zwei Karten kommen):** Outs x 4 = ungefaehre Equity in Prozent.
- **Turn (eine Karte kommt):** Outs x 2 = ungefaehre Equity in Prozent.
- Korrektur: Ab 10+ Outs ist `Outs x 4` etwas zu optimistisch, ziehe ~2--3% ab.

### 5.4 Wann Top Pair folden

Top Pair (z. B. A auf A-9-4 Board mit AK) ist normalerweise stark, aber es gibt Situationen,
in denen ein Fold korrekt ist:

**Monotone Boards (drei gleiche Farben):**
- Wenn du keinen Flush Draw hast, ist deine Equity stark reduziert.
- Gegner, die auf monotonen Boards betten/raisen, haben haeufig einen gemachten Flush.
- Top Pair ohne passende Farbe: Oft nur ~25--35% Equity gegen eine Betting-Range.

**Paired Boards (z. B. 9-9-4):**
- Wenn der Gegner aggressiv spielt, hat er haeufig Trips.
- Top Pair ist auf Paired Boards oft nur Second Best.
- Besonders gefaehrlich: Wenn der Gegner aus dem BB callt und dann donk-bettet.

**Starke Aggression (Raise auf dem Turn/River):**
- Ein Raise am Turn oder River ist fast immer ein starkes Zeichen.
- Viele Freizeitspieler raisen am Turn/River nur mit Zwei Paaren oder besser.
- Top Pair folden gegen Turn-Raise: Oft korrekt, besonders ohne Redraws.

**Multiway-Pots:**
- Top Pair verliert massiv an Wert, wenn mehrere Spieler im Pot sind.
- In einem 3-Way-Pot am Flop: Top Pair ist oft nur ein Bluff-Catcher.

### 5.5 Semi-Bluff Equity-Threshold

Ein Semi-Bluff (z. B. All-In mit Flush Draw) ist profitabel, wenn:

```
Fold-Equity + (Call-Wahrscheinlichkeit * Equity wenn gecallt) > Break-Even
```

**Minimum-Equity fuer Semi-Bluffs:**
- **Mit Fold-Equity (~30--40% Fold-Wahrscheinlichkeit):** Mindestens ~25% Equity reicht.
- **Ohne Fold-Equity (sicher gecallt):** Mindestens ~33% Equity (bei Pot-Size-Bet) bzw. ~40% bei Overbet.
- **Als grobe Faustregel:** Mindestens **30% Equity + etwas Fold-Equity** fuer einen profitablen Semi-Bluff.

**Gute Semi-Bluff-Kandidaten:**
- Flush Draw + Overcards (~45% Equity, exzellent)
- OESD + Pair (~45% Equity, exzellent)
- Flush Draw (~36% Equity, gut)
- OESD (~32% Equity, gut)
- Gutshot (~17% Equity, nur mit signifikanter Fold-Equity)

**Schlechte Semi-Bluff-Kandidaten:**
- Backdoor Draws ohne weitere Equity (~6%, zu wenig)
- Gutshot ohne Overcards (~9% Turn, selten profitabel)

### 5.6 River-Calls: MDF und Bluff-Catching

**Minimum Defense Frequency (MDF):**

Die MDF beschreibt, wie oft du mindestens callen (oder raisen) musst, damit der Gegner
nicht profitabel mit jeder Hand bluffen kann.

```
MDF = Pot / (Pot + Bet-Size)
```

| Bet-Size | MDF (wie oft du mindestens callen musst) |
|----------|------------------------------------------|
| 33% Pot | 75% |
| 50% Pot | 67% |
| 66% Pot | 60% |
| 75% Pot | 57% |
| 100% Pot | 50% |
| 150% Pot | 40% |
| 200% Pot | 33% |

**Wann Bluff-Catch:**
- Deine Hand ist zu gut zum Folden, aber zu schwach zum Value-Raisen.
- Der Gegner hat genug Bluffs in seiner Range (z. B. verpasste Draws).
- Dein Hand blockt Value-Haende des Gegners (z. B. du haeltst A, Gegner bettet -- er hat seltener AK/AA).

**Wann aufgeben:**
- Deine Hand blockt Bluffs (z. B. du haeltst Flush-Blocker, Gegner hat weniger verpasste Flush Draws).
- Der Gegner ist ein Spielertyp, der am River selten blufft (viele Freizeitspieler bluffen zu wenig am River).
- Die Bet-Size ist extrem gross (Overbet), was auf Polarisierung hinweist -- wenn du nicht die
  Range hast, die callen kann, folde.
- Es gibt keine verpassten Draws auf dem Board (woher soll der Bluff kommen?).

---

## 6. Haeufige Fehler von Freizeitspielern in MTTs

### 6.1 Zu tight bei Short Stacks

**Problem:** Spieler mit 10--12 BB warten auf "gute Haende" und blinden sich auf 5--6 BB herunter.

**Warum das ein Fehler ist:**
- Bei 10--12 BB hat ein Shove noch gute Fold-Equity.
- Bei 5--6 BB callt fast jeder, und die Fold-Equity ist weg.
- Ein 10-BB-Shove mit K9s vom BTN ist profitabel; ein 5-BB-Shove damit ist zwar auch noch ok,
  aber du hast 5 BB an Blinds/Antes verschenkt.

**Erkennungszeichen:** Spieler foldet am BTN mit 10 BB und einer spielbaren Hand wie A5o, KTs, 77.

### 6.2 Min-Raise bei 10--15 BB statt Shove

**Problem:** Spieler raist auf 2 BB mit einem 12-BB-Stack und muss dann auf einen 3-Bet
entscheiden, ob er 10 BB mehr investiert.

**Warum das ein Fehler ist:**
- Ein Min-Raise bindet 2 BB. Auf einen Reshove muss man entweder Call (schlecht mit marginaler Hand)
  oder Fold (hat 2 BB verschenkt, die beim Shove Fold-Equity gehabt haetten).
- Shove mit 12 BB erzeugt maximalen Druck und vermeidet Post-Flop-Fehler.

**Ausnahme:** Mit 20+ BB oder Premium (AA, KK) kann ein kleinerer Raise sinnvoll sein,
um Action zu bekommen.

### 6.3 Zu loose callen gegen All-ins aus frueher Position

**Problem:** Spieler callt UTG-Shove mit KTo oder A8o.

**Warum das ein Fehler ist:**
- UTG-Shove-Range ist sehr tight (siehe Abschnitt 1.1).
- KTo hat gegen eine UTG-10-BB-Range nur ~35% Equity.
- A8o ist haeufig von ATo+, AJs+ dominiert.

**Faustregel:** Gegen UTG-Shoves braucht man typischerweise 99+, AQs+, AKo.

### 6.4 Dominated Aces ueberbewerten

**Problem:** Spieler sieht "Ass" und wird aufgeregt. A2o--A6o wird wie eine Premium-Hand behandelt.

**Realitaet:**
- A2o hat gegen eine typische Calling-Range nur ~35--38% Equity (oft dominiert von ATo+).
- A5s ist besser als A6o (Suited, Straight-Moeglichkeit).
- Dominated Aces von fruehen Positionen zu shoven ist bei 15+ BB ein Fehler.

**Wo Dominated Aces ok sind:**
- SB vs. BB Shove (breite Range gegen breite Range, Domination weniger wahrscheinlich).
- BTN Shove bei kurzen Stacks (<10 BB, braucht nicht viel Equity).
- PKO wenn du coverst und das Bounty gross ist.

### 6.5 In Satellites zu aggressiv

**Problem:** Spieler spielt Chip-EV in einem Satellite und riskiert sein Ticket.

**Warum das ein Fehler ist:**
- In Satellites zaehlt nur Ueberleben.
- Ein "profitabler" All-In, der 55% Equity hat, ist trotzdem ICM-negativ,
  wenn du genug Chips hast, um das Ticket sicher zu holen.

### 6.6 Ergebnis-Denken

**Problem:** "Ich habe mit KK gegen A7o verloren, also war mein All-In schlecht."

**Realitaet:**
- Poker ist ein Wahrscheinlichkeitsspiel. KK gegen A7o hat ~70% Equity.
- In 30% der Faelle verliert man. Das aendert nichts an der Qualitaet der Entscheidung.
- **Bewerte die Entscheidung, nicht das Ergebnis.**

### 6.7 Overshoves bei Deep Stacks

**Problem:** Spieler geht mit AQ All-In fuer 60+ BB.

**Warum das ein Fehler ist:**
- Bei 60+ BB wird AQ nur von schlechteren Haenden gecallt (selten) und
  von besseren Haenden (AA, KK, QQ, AK) gesnapped.
- Standard: 3-Bet auf ~6--8 BB, dann Post-Flop spielen.
- AQ ist eine Hand, die von Raise/Fold und Post-Flop-Spiel profitiert, nicht vom All-In.

**Ausnahme:** AQ All-In ist bei ~20 BB als 4-Bet-Shove voellig korrekt (gute Blocker, genug Equity).

---

## 7. Bewertungskriterien fuer die Hand-Analyse

### 7.1 Bewertungsskala

| Bewertung | Bedeutung | EV-Unterschied zur optimalen Linie |
|-----------|-----------|-------------------------------------|
| `gut` | Korrekte Entscheidung oder sehr nah dran. Kein realistisch besserer Spielzug. | < 0.5 BB |
| `knapp` | Vertretbare Entscheidung, aber eine leicht bessere Alternative existiert. Der Spieler zeigt Verstaendnis, verpasst aber eine Nuance. | 0.5--2 BB |
| `fehler` | Klarer Fehler. Eine deutlich bessere Alternative ist offensichtlich. | > 2 BB oder fundamental falsche Linie |

### 7.2 Wann ist ein Spot "knapp" vs. "fehler"?

**Typische "knapp"-Situationen:**
- Shove mit A9o am CO bei 13 BB statt Fold. (Marginaler Shove, Chip-EV leicht +, aber riskant.)
- Call eines BTN-Shoves mit KTs im BB bei 12 BB. (Mathematisch knapp, Pot Odds und gegnerische Range machen es grenzwertig.)
- C-Bet 2/3 Pot statt 1/3 Pot auf trockenem Board. (Funktioniert, aber Sizing koennte effizienter sein.)
- Open-Raise statt Limp-Reraise mit AA auf dem BTN. (Beide Linien sind profitabel.)

**Typische "fehler"-Situationen:**
- Fold mit 88 am BTN bei 8 BB. (Klarer Shove, verschenkt massiv Fold-Equity und Chip-EV.)
- Call eines UTG-Shoves mit K8o im BB bei 15 BB. (Massiv hinter gegen UTG-Range.)
- Min-Raise/Fold mit 10 BB. (Verschenkt 2 BB ohne Grund, Shove waere klar besser.)
- Limp mit A5s am CO bei 12 BB. (Komplett falsche Linie, Shove oder Fold.)
- Open-Shove mit 50+ BB ohne besonderen Grund. (Viel zu aggressiv, verschenkt Post-Flop-Edge.)
- Fold in einem Satellite wenn man als Big Stack in den Blinds ist und nichts investieren muss.

**Grenzfaelle und wie man entscheidet:**
- **Ist die Alternative offensichtlich?** Wenn ein durchschnittlicher MTT-Spieler die bessere
  Linie sofort sehen wuerde --> `fehler`.
- **Erfordert die bessere Linie Solver-Wissen?** Wenn nur ein Profi oder Solver die Nuance
  erkennt --> `knapp`.
- **Wie gross ist der EV-Verlust?** Unter ~1 BB Unterschied --> eher `knapp`. Ueber ~2 BB --> `fehler`.
- **Fundamental falsche Spielweise?** (z. B. Limpen statt Shoven bei 10 BB) --> immer `fehler`,
  unabhaengig vom EV-Verlust.

### 7.3 Formulierung der Analyse

Jede Analyse sollte enthalten:
1. **Was der Spieler getan hat** (kurz).
2. **Was die beste Alternative waere** (konkret mit Zahlen).
3. **Warum** (Pot Odds, Range-Analyse, ICM, Position).
4. **Bewertung** (`gut`, `knapp`, `fehler`).
5. **Merksatz** (eine Zeile, die der Spieler sich merken kann).

**Beispiel-Analyse:**

> Du hast am CO mit A9o und 13 BB geshovt. Deine Range sollte hier eher ab A9s+/AT+
> beginnen, A9o ist knapp unter der Schwelle. Allerdings: Mit Antes und dem Dead Money
> ist der Shove nur minimal -EV (~0.3 BB). **Bewertung: knapp.** Merksatz: *Offsuit-Aces
> ab ATo shoven, A9o nur mit Antes und gutem Timing.*

---

## 8. Spezielle Situationen

### 8.1 Limp-Reraise-Spots erkennen

**Muster:** Ein Spieler limpt aus frueher Position (UTG/UTG1), dann re-raist er ueberAll-In
nach einem Raise.

**Was es bedeutet:**
- In 90%+ der Faelle hat der Limper AA oder KK. Manchmal QQ/AKs.
- Freizeitspieler nutzen diesen Move fast ausschliesslich mit Monstern.
- Manche balancieren mit AKs, QQ, oder sogar JJ -- aber selten.

**Korrekte Reaktion:**
- Folde alles ausser AA, KK (und ggf. QQ wenn du Pot-Odds bekommst).
- Wenn du 15+ BB hast und der Limper-Reraise dich All-In setzt: Du brauchst
  typischerweise >40% Equity gegen AA-KK. Nur AA und KK haben das.
- **Merksatz:** UTG-Limp-Reraise = extrem starke Hand. Nicht hero-callen.

### 8.2 Multiway-Pots

**Grundregel:** Je mehr Spieler im Pot, desto staerker muss deine Hand sein.

**Preflop Multiway:**
- Cold-Call in Multiway-Pots nur mit Haenden, die gut Multiway spielen:
  Kleine Paare (Set-Mining), Suited Connectors (Straights/Flushes), Suited Aces.
- Vermeide Offsuit-Broadway-Haende (KJo, QTo) Multiway -- oft dominiert.

**Postflop Multiway:**
- C-Bet-Frequenz drastisch senken (von ~60% Heads-Up auf ~25% Multiway).
- Nur mit starken gemachten Haenden oder starken Draws betten.
- Top Pair ohne Kicker ist Multiway ein Bluff-Catcher, kein Value-Bet.
- Vorsicht mit Overbets Multiway -- mindestens einer hat oft was.

**Equity-Verteilung Multiway:**
- In einem 3-Way-Pot hat jeder Spieler im Schnitt ~33% Equity.
- Top Pair hat Multiway oft nur 50--55% (statt 70%+ Heads-Up).
- Sets und Flushes steigen im Wert, Overkarten und schwache Paare sinken.

### 8.3 Heads-Up Push/Fold bei 10--15 BB

Im Heads-Up (2 Spieler) sind die Ranges extrem breit, da nur SB und BB existieren.

**SB Shove-Range (Heads-Up):**

| Stacksize | Shove-Range |
|-----------|-------------|
| 5 BB | ~100% aller Haende |
| 8 BB | ~85% aller Haende (Folde nur 32o--52o, 42o, 43o, etc.) |
| 10 BB | 22+, A2s+, A2o+, K2s+, K2o+, Q2s+, Q4o+, J3s+, J6o+, T4s+, T7o+, 95s+, 97o, 84s+, 86o, 74s+, 64s+, 53s+, 43s |
| 12 BB | 22+, A2s+, A2o+, K2s+, K3o+, Q3s+, Q6o+, J5s+, J8o+, T6s+, T8o+, 96s+, 86s+, 75s+, 65s, 54s |
| 15 BB | 22+, A2s+, A2o+, K2s+, K5o+, Q5s+, Q8o+, J7s+, J9o+, T7s+, T9o, 96s+, 86s+, 76s, 65s |

**BB Call-Range gegen SB Shove (Heads-Up):**

| Stacksize | Call-Range |
|-----------|-----------|
| 5 BB | ~75% aller Haende (fast alles callen) |
| 8 BB | 22+, A2s+, A2o+, K2s+, K5o+, Q5s+, Q8o+, J7s+, J9o+, T7s+, T9o, 96s+, 86s+, 76s, 65s |
| 10 BB | 22+, A2s+, A2o+, K2s+, K7o+, Q7s+, Q9o+, J8s+, J9o+, T8s+, T9o, 97s+, 87s, 76s |
| 12 BB | 22+, A2s+, A3o+, K4s+, K8o+, Q8s+, QTo+, J8s+, JTo, T8s+, 98s, 87s |
| 15 BB | 22+, A2s+, A5o+, K7s+, KTo+, Q9s+, QTo+, J9s+, JTo, T8s+, 98s |

### 8.4 4-handed / 5-handed Anpassungen

An kleineren Tischen (z. B. Final Table mit 4--5 Spielern) veraendern sich die Ranges
deutlich, weil weniger Spieler nach dir agieren.

**Faustregel:**
- **5-handed:** Spiele etwa wie HJ--CO am vollen Tisch.
- **4-handed:** Spiele etwa wie CO--BTN am vollen Tisch.
- **3-handed:** Spiele etwa wie BTN--SB am vollen Tisch.

**Konkret (Open-Raise-Range bei 20 BB, 5-handed):**

| Position (5-handed) | Entspricht (9-handed) | Range |
|---------------------|-----------------------|-------|
| UTG (5-h) | ~HJ (9-h) | 66+, A8s+, ATo+, KJs+, KQo, QJs |
| MP (5-h) | ~CO (9-h) | 55+, A5s+, A9o+, KTs+, KJo+, QTs+, JTs |
| BTN (5-h) | BTN (9-h) | 33+, A2s+, A5o+, K6s+, K9o+, Q8s+, QTo+, J8s+, JTo, T8s+, 98s |
| SB (5-h) | SB (9-h) | Wie SB-Tabelle oben |
| BB (5-h) | BB (9-h) | Calling-Ranges leicht erweitern (~5%) |

### 8.5 Vermeidung von 5-Bet/Fold

**Grundregel:** Wenn du 5-bettest, sei bereit All-In zu gehen.

**Warum?**
- Eine 5-Bet bindet typischerweise 60--80% deines Stacks.
- Danach zu folden verschwendet die investierten Chips.
- 5-Bet/Fold existiert eigentlich nur bei extrem tiefen Stacks (100+ BB),
  und selbst dann selten.

**In der Praxis (MTTs, 20--40 BB):**
- 4-Bet = All-In. Es gibt keinen Grund fuer eine nicht-All-In 4-Bet bei 20--25 BB.
- Bei 30--40 BB: 4-Bet kann etwas kleiner sein (~2.2x der 3-Bet), aber plane den Stack
  dann entweder zu committen oder eine Premium-Hand zu haben.

### 8.6 Gegen Squeeze-Reraises bei Deep Stacks

**Situation:** Du raist, jemand callt, und ein dritter Spieler 3-bettet (Squeeze).

**Bei 20--30 BB:**
- **Shove:** Mit TT+, AQs+, AKo. Du bist committed und hast gute Equity.
- **Fold:** Mit marginalen Haenden (kleine Paare, Suited Connectors, schwache Broadway).
- **Kein Mittelweg:** Nicht callen und dann Post-Flop in schwierige Spots geraten.

**Bei 30--50 BB:**
- **Call (selten):** Nur mit Haenden, die Post-Flop gut spielen UND Position haben (z. B. JTs, 99 in Position).
- **4-Bet-Shove:** AA, KK, QQ, AKs. Manchmal als Bluff mit A5s/A4s.
- **Fold:** Alles andere, besonders Offsuit-Broadway ohne Position.

**Warum kein Mittelweg?**
- Ein Call blaest den Pot auf, der urspruengliche Caller kommt ggf. auch mit,
  und du spielst einen grossen Pot ohne Initiative.
- Der Squeeze hat Stacks effektiv reduziert -- ein SPR (Stack-to-Pot-Ratio) von
  unter 3 bedeutet, dass Post-Flop-Skill kaum Einfluss hat.

---

## Anhang: Schnellreferenz-Tabellen

### A. Preflop All-In Equity (haeufige Matchups)

| Hand 1 | Hand 2 | Equity Hand 1 |
|--------|--------|----------------|
| AA | KK | 82% |
| AA | AKs | 87% |
| AA | QQ | 81% |
| KK | AKo | 70% |
| KK | QQ | 82% |
| QQ | AKs | 54% |
| QQ | JJ | 82% |
| JJ | AKo | 57% |
| AKs | AQs | 71% |
| AKo | 88 | 45% |
| AKo | QJs | 59% |
| AKs | 76s | 60% |
| 77 | A5s | 55% |
| 77 | QJs | 54% |
| KQs | ATo | 56% |
| A2o | K9s | 54% |

### B. Stack-Groessen in BB und Spielstrategie

| Stack (BB) | Strategie |
|------------|-----------|
| 1--5 | Push mit fast allem, Fold-Equity minimal |
| 6--10 | Push/Fold. Kein Raise/Fold, kein Limpen. |
| 11--15 | Primaer Push/Fold. Raise/Fold nur mit sehr starken Haenden. |
| 16--20 | Uebergangszone. Open-Raise wird Standard, Shove fuer mittlere Range. |
| 21--30 | Standard Open-Raise. 3-Bet-Shove oder Flat-Call moeglich. |
| 31--50 | Vollstaendiges Postflop-Spiel. Raise-Sizing 2--2.5 BB. |
| 50+ | Tiefes Spiel. Implied Odds wichtig. Set-Mining, Speculative Hands gewinnen an Wert. |

### C. Positions-Reihenfolge und Vorteil (9-handed)

```
Fruehe Position (EP):  UTG, UTG1          -- tighteste Ranges
Mittlere Position (MP): MP                 -- etwas breiter
Late Position (LP):     HJ, CO, BTN       -- breiteste Open-Ranges
Blinds:                 SB, BB             -- reagieren auf Opens
```

**Positionsvorteil:** Je spaeter die Position, desto breiter die Range, weil weniger
Spieler nach dir agieren koennen. Der BTN ist die profitabelste Position.
