# Werkzeuge einrichten (P36)

*Erstellt am 18.12.2026. Die Skripte wurden im Container ausgeführt.*

## Was du brauchst

| Was | Wofür |
|---|---|
| Ubuntu 24.04 (VM oder WSL) mit `python3` (3.9 oder neuer wegen `graphlib`) | Module 2 bis 6, 9 bis 13 |
| `restic` und `bc` | Modul 7 (`restic` 0.16.4 im Test) |
| optional: Windows-Testlabor (Domänencontroller, Sicherungsdatenträger) | Modul 8, im Kurs nicht ausgeführt |

Installation: `sudo apt install restic bc python3`.

## Regeln

1. Wiederherstellungen nur in einer **Testumgebung** üben, nie über Produktivdaten; Modul 7 arbeitet mit eigenen Testdaten im Modulordner.
2. Alle Zahlen und Namen der Beispiele sind erfunden; eigene Werte mit den Fachbereichen abstimmen.

## Aufräumen

Modul 7 legt Testdaten und ein Repository im Modulordner an; lösche den Ordner `lab` nach der Übung.
