# Werkzeuge einrichten (P33)

*Erstellt am 18.12.2026. Die Skripte wurden im Container ausgeführt, nicht auf einem Speicherserver.*

## Was du brauchst

| Was | Wofür |
|---|---|
| Ubuntu 24.04 (VM) als `root`, mit Loop-Geräten (`losetup`) | Module 1, 4, 6, 7, 10 |
| `e2fsprogs`, `xfsprogs`, `util-linux` | Module 1, 4 |
| `tgt` (Userspace-Target), `libiscsi-bin` (`iscsi-ls`, `iscsi-inq`) | Module 6, 7 |
| `smartmontools` | Modul 10 |
| `mdadm` | Modul 3 (zeigt im Container nur eine Fehlermeldung, weil das Kernelmodul `md_mod` fehlt) |
| `python3` | alle Rechen- und Prüfmodelle |

Installation: `sudo apt install e2fsprogs xfsprogs tgt libiscsi-bin smartmontools mdadm`.

## Vorbereiten

1. Prüfe `losetup -f` (freies Loop-Gerät) und `python3 --version`.
2. **Nur im Testlabor** und nie auf einem Rechner mit wichtigen Daten: Die Skripte legen Loop-Geräte und Dateisysteme an.
3. Für die echten Schritte der Module 3 und 6 brauchst du eine VM mit leeren Test-Platten (Hyper-V-Labor des Lehrplans, nicht aufgebaut).

## Aufräumen

Prüfe nach den Läufen: `losetup -a` (keine Geräte der Übung), `mount | grep loop` und dass keine `tgtd`-Prozesse laufen.
