# Codex

## Refactoring der Kabelsteuerung

Ich habe einen refaktorierten SCL-Vorschlag unter `refactor/kabelsteuerung_refactored.scl` abgelegt.

Schwerpunkte:
- Konstanten für bisher magische Zahlen
- gebündelte Zumbach-Fehlerlogik für Spark und ODAC
- Schleifen statt mehrfach kopierter Zähler-Aufrufe
- zentraler Resetblock für Wickel-Aktionen
