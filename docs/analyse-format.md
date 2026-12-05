# Format der analyse.json

Liegt im jeweiligen Monatsordner, z. B. `Pictures\Poker\Analyse\2026-12\analyse.json`.

```json
{
  "version": 1,
  "month": "2026-12",
  "hands": {
    "<Dateiname des Screenshots>": {
      "verdict": "gut | knapp | fehler",
      "title": "Kurzer Titel, z. B. 'A7o Re-Shove gegen UTG-Open'",
      "game": "Turniername, z. B. 'Daily Hyper $5'",
      "cards": "Hand, z. B. 'A♠ 7♣'",
      "position": "UTG | HJ | CO | BTN | SB | BB …",
      "stack": "z. B. '~16 BB'",
      "category": "Fehler-Kategorie (für 'häufigste Baustellen'), z. B. 'Preflop-Shove', 'Gegen 3-Bet', 'Call gegen All-in', 'Fold gegen Raise', 'Turn/River-Druck', 'Preflop-Range', 'Semi-Bluff', 'Fold gegen Bet'",
      "summary": "Urteil in 1–2 Sätzen",
      "streets": [
        { "street": "Preflop", "rating": "gut | knapp | fehler | –", "text": "Begründung" },
        { "street": "Flop K♣Q♣4♣", "rating": "…", "text": "…" }
      ],
      "better": "Was besser gewesen wäre",
      "takeaway": "Merksatz in einem Satz",
      "analyzedAt": "JJJJ-MM-TT",
      "note": "(optional, schreibt das Tool: Chris' eigene Notiz)",
      "doneAt": "(optional, schreibt das Tool: Datum des Abhakens)"
    }
  }
}
```

Der Schlüssel ist exakt der Dateiname (inkl. Leerzeichen und Sonderzeichen wie `$` und `#`).
Abgehakte Screenshots liegen in `analysiert\` – der Eintrag bleibt trotzdem in `hands`.
