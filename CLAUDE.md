# Poker-Tools

Persönliche Poker-Tools von Chris (GGPoker, MTTs, Twitch: CreeD_XCVI).
Sprache für Antworten, Analysen und UI: **Deutsch**.

## Hosting
- **Live:** https://poker-tools.naumann-christopher.workers.dev
- **GitHub:** https://github.com/Naumann96/poker-tools
- **Deploy:** `npx wrangler deploy` (Cloudflare Workers)
- `.assetsignore` filtert Hilfsdateien raus – nur HTML + docs werden deployed.

## Apps
- `index.html` – App-Übersicht (Startseite)
- `Poker-Analyse.html` – Hand-Analyse (Screenshots bewerten & erledigen)
- `Poker-Ranges.html` – Preflop Charts (RFI, Push/Fold, 3-Bet, Defense)

## Hand-Analyse: Wie es funktioniert
1. Chris speichert nach dem Spielen Screenshots unsicherer Hände (GGPoker-Hand-Replayer) in
   `C:\Users\nauma\Pictures\Poker\Analyse\JJJJ-MM\` – ein Ordner pro Monat, z. B. `2026-12`.
2. Claude analysiert **nur neue Screenshots**, die noch nicht in `analyse.json` stehen (Befehl: `/analysiere`).
   Bereits analysierte Hände werden nie erneut analysiert. ZIP-Dateien von GGPoker liefern Hand Histories,
   aber nur Hände mit Screenshots werden analysiert.
3. Chris öffnet die Hand-Analyse, wählt einmalig den Ordner `Analyse` und sieht:
   Liste mit Ampel | Screenshot | Einschätzung.
4. „✓ Erledigen” (Button oder Taste A) verschiebt den Screenshot in `JJJJ-MM\analysiert\`.

**Screenshots und analyse.json gehören NICHT ins Repo** – sie liegen im Bilder-Ordner.

## Weitere Dateien
- `docs/analyse-format.md` – Format der `analyse.json`.
- `.claude/commands/analysiere.md` – Ablauf zum Analysieren neuer Hände.

## Regeln für die Weiterentwicklung
- Jede App bleibt **eine selbstständige HTML-Datei** (HTML + CSS + JS inline). Kein Framework.
- Bestehende `analyse.json`-Dateien müssen weiter funktionieren (Felder nur ergänzen, nie umbenennen).
- Design: dunkel, Akzent `#00e1a8`, gut `#2fd27a`, knapp `#ffb547`, Fehler `#ff5a5f`.
- Chris mag einfache Lösungen und kurze Vorschläge, bevor größere Änderungen umgesetzt werden.
- Nach Änderungen kurz im Browser prüfen (Liste, Filter, Blättern mit ← →, Erledigen).

## Regeln für die Hand-Analyse
- Ehrlich bewerten: `gut` (richtig), `knapp` (vertretbar/Feinheit), `fehler` (klarer Fehler).
- Konkret mit Zahlen: Stack in BB, Pot Odds / benötigte Equity, typische Ranges, Position.
- MTT-Kontext beachten: Push/Fold unter ~15 BB, ICM (Bubble, Final Table, Pay Jumps), Bounties.
- Ergebnis-Denken vermeiden: Bewertet wird die Entscheidung, nicht ob die Hand gewonnen wurde.
- Bei knappen Spots sagen, dass es knapp ist – kein Solver-Ersatz.
- Verständlich für einen ambitionierten Freizeitspieler, kurze Sätze, ein Merksatz pro Hand.
- GG verbietet Tools, die den Client auslesen oder automatisieren – nichts dergleichen bauen.
