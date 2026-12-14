# Labor und Werkzeuge einrichten

*Erstellt am 14.12.2026. Die Skripte wurden im Cloud-Container erneut ausgeführt, das Hyper-V-Labor wurde nicht aufgebaut.*

## Rechner

| Name | Rolle | Adresse |
|---|---|---|
| `lv01` | Linux-Server (Debian oder Ubuntu) mit vier zusätzlichen virtuellen Platten zu je 2 GB | 10.54.0.2/24 |

Switch: privat, `Lab-LVM`, Netz `10.54.0.0/24`. Alle Namen sind erfunden.

## Vorbereiten

1. Privaten Switch und `lv01` anlegen, vier Platten anhängen (Befehle in Modul 01, Aufgabe 4). Prüfpunkt der VM vor dem Anhängen anlegen.
2. Pakete installieren: `sudo apt install lvm2 xfsprogs quota fdisk mdadm`. Im Container wurden `lvm2`, `xfsprogs`, `quota` und `fdisk` unter Ubuntu 24.04 installiert; `mdadm` nicht.
3. Python 3 für die Modellskripte (`grenzen.py`, `lvm_modell.py`, `vergleich.py`, `fstab_pruefen.py`, `quota_modell.py`, `schwelle.py`): `python3 --version`.
4. Den Kursordner auf `lv01` bereitstellen (zum Beispiel `git clone`); die Skripte brauchen die gemeinsame Datei `lab.sh` im Kursordner.

## Testdaten

Die Skripte legen Image-Dateien unter `/tmp/p54` an, binden sie als Loop-Geräte ein und entfernen alles am Ende (`lab_down`). Alle Daten sind erfunden. `fsck_ext4.sh` und `xfs_repair.sh` beschädigen absichtlich Image-Dateien: niemals gegen echte Geräte ausführen.

## Aufräumen

Nach jedem Skript: `losetup -a` und `mount | grep p54` müssen leer sein. Wurde ein Skript abgebrochen, räumt `sudo bash -c '. lab.sh; lab_down'` im Kursordner auf (aus der Hilfsdatei abgeleitet, nicht getestet). Bei LVM-Versuchen auf `lv01`: aushängen, `lvremove`, `vgremove`, `pvremove` (Modul 02).
