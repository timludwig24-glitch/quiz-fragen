# Fragenpakete

Öffentliche Fragenpakete für ein Quizspiel. Die App lädt `index.json` und die dort genannten Dateien.

- Neues Paket: Datei `JJJJ-MM.json` hinzufügen und in `index.json` eintragen.
- Korrektur: Datei ändern und in `index.json` die Zahl `v` um eins erhöhen.
- Aufbau einer Frage: `["Frage", "Antwort", null, "Erklärung", "Kennung"]`, fünf Stufen von leicht bis schwer.
- Die Kennung ist einmalig und bleibt für immer gleich, auch wenn der Text korrigiert wird.
- Hier liegen nur Fragen, keine Schlüssel, Passwörter oder persönlichen Daten.
