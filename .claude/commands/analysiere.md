Analysiere meine neuen Poker-Hände.

1. Finde in `C:\Users\nauma\Pictures\Poker\Analyse\` den neuesten Monatsordner (`JJJJ-MM`).
   Wenn ich einen Monat nenne ($ARGUMENTS), nimm diesen.
2. Lies dort `analyse.json` (falls vorhanden). Sammle alle Screenshots (`.png`, `.jpg`) direkt im
   Monatsordner (nicht im Unterordner `analysiert`), die noch keinen Eintrag in `hands` haben.
3. Sieh dir jeden dieser Screenshots an und bewerte die Hand nach den Regeln in `CLAUDE.md`.
4. Ergänze die Einträge in `analyse.json` im Format aus `docs/analyse-format.md`.
   Vorhandene Einträge (auch `note` und `doneAt`) nicht verändern. Datei als UTF-8 speichern.
5. Antworte kurz: wie viele Hände neu analysiert, wie viele gut / knapp / Fehler,
   die 1–2 wichtigsten Fehler in je einem Satz, und dass ich das Tool neu laden soll (F5).
