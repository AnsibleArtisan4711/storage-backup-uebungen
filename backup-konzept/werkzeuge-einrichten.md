# Labor und Werkzeuge einrichten

*Erstellt am 18.12.2026. Die Linux-Skripte wurden im Cloud-Container ausgeführt; das Hyper-V-Labor wurde nicht aufgebaut, restic und PowerShell waren dort nicht vorhanden.*

## Rechner

| Name | Rolle |
|---|---|
| `srv-lin01` (Debian 12 oder Ubuntu) | Linux-Module 02 bis 05, 07 bis 13 |
| `bkp01` (Debian 12) | zweites Ziel für Kopien und unveränderliche Sicherung (Modul 10) |
| `srv-win01` (Windows Server) | nur Modul 06; zwei zusätzliche Platten |

## Pakete (Linux)

```bash
sudo apt update
sudo apt install rsync restic gpg openssl python3 tar
rsync --version | head -n 1; restic version; python3 --version
```

*Erwartet im Test:* rsync 3.2.7, restic 0.16.4 (Debian 12 enthält vermutlich eine ältere Version, Ausgaben können abweichen), Python 3.13, GNU tar 1.35, gpg 2.4.4, openssl 3.0.13. Für Modul 10 brauchst du root-Rechte und ein Dateisystem, das `chattr +i` unterstützt (zum Beispiel ext4).

## Testdaten

Die Skripte legen Arbeitsordner `labNN` im jeweiligen Modulordner an und löschen sie zu Beginn selbst. Kennwörter wie `LabKennwort-nur-fuer-Uebung` sind Laborwerte. Alle Namen, Zahlen und Adressen sind erfunden.

## Aufräumen

`rm -rf labNN` im Modulordner. In Modul 10 vorher `sudo chattr -R -i lab10`, falls ein Lauf abgebrochen wurde. Auf der Windows-VM nur die Testordner entfernen.
