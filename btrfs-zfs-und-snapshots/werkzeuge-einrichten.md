# Ausstattung für das Labor Btrfs, ZFS und Snapshots

*Erstellt am 18.12.2026. Die Skripte wurden im Container mit Loop-Geräten geprüft, nicht in Hyper-V.*

## Was du brauchst

| Was | Wofür |
|---|---|
| ein Wegwerf-Linux-Rechner (Ubuntu 24.04 im Test), `root`, Kernel mit Btrfs | alle Module mit Skripten |
| Pakete `btrfs-progs` (im Test v6.6.3), `e2fsprogs` (`filefrag`), `util-linux` (`losetup`, `mount`), `python3` | Module 1 bis 10 |
| Paket `btrfs-compsize` (Programm `compsize`) | Modul 7 |
| OpenZFS | im Kurs nicht ausgeführt; nur zum eigenen Nachprüfen der Textdateien |
| optional: Hyper-V-VM `fs01` mit vier Platten à 2 GB | echtes Labor, im Kurs nicht aufgebaut |

## Vorbereiten

1. `sudo apt install btrfs-progs btrfs-compsize e2fsprogs util-linux python3`.
2. Alle Skripte nacheinander: `sudo bash run_all.sh` im Kursordner. Die Skripte legen Image-Dateien und Loop-Geräte unter `/tmp/p34` an und räumen sie am Ende auf; Modul 6 beschädigt dabei absichtlich Image-Dateien.
3. **Niemals gegen echte Geräte ausführen.**

## Testdaten

Alle Daten, Namen und Pools sind erfunden und gelten nur im Labor.

## Aufräumen

Prüfe nach den Läufen: `losetup -a` (keine Geräte mit `/tmp/p34`), `mount | grep p34` (leer), `ls /tmp/p34` (muss fehlen).
