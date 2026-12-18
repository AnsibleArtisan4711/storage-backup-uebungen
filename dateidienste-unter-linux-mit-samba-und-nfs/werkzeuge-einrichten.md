# Ausstattung für das Dateidienste-Labor

*Erstellt am 18.12.2026. Die Samba-Skripte wurden im Container geprüft, nicht in Hyper-V und nicht mit Windows- oder NFS-Clients.*

## Was du brauchst

| Was | Wofür |
|---|---|
| `fs01` (Debian oder Ubuntu Server), `10.55.0.2` | alle Module; Pakete `samba`, `smbclient`, `acl`, für NFS `nfs-kernel-server` |
| `lx01` (Linux), `10.55.0.20` (Vorschlag) | Clientzugriff; Pakete `smbclient`, `cifs-utils`, `nfs-common` |
| `win11` (Windows 11), `10.55.0.10` (Vorschlag) | Clientzugriff in den Modulen 2, 3 und 7 |
| privater Switch `Lab-Dateidienste`, Netz `10.55.0.0/24`, statisch | alle VM-Teile |

## Vorbereiten

1. Die Skripte der Reihe laufen **ohne VMs** auf jedem Linux-Rechner mit Samba, `smbclient` und `acl`: `sudo apt install samba smbclient acl`. Sie starten einen eigenen Samba-Server auf `127.0.0.1:4455` mit Arbeitsordner `/tmp/p55`, legen `anna`, `ben` und die Gruppe `projekt` an und entfernen sie am Ende.
2. **Nicht auf einem Rechner mit laufendem Samba oder wichtigen Benutzern ausführen**; nimm ein Wegwerf-System (VM oder Container).
3. Alle Skripte gleichzeitig: `sudo bash run_all.sh` im Kursordner; Ausgaben landen in `NN-name/beispiele/`.
4. Die VM-Teile (Hyper-V, Windows-Client, NFS, Domäne) sind nicht bestätigt; baue sie nur im Labor.

## Testdaten

Das Passwort `Geheim-123`, die Benutzer und das Netz `10.55.0.0/24` sind erfunden und gelten nur im Labor.

## Aufräumen

`lab_down` im Skript löscht Benutzer, Gruppe und `/tmp/p55`. Prüfe danach mit `getent passwd anna` und `ls /tmp/p55`, dass nichts übrig ist. Prüfpunkte der VMs löschst du erst nach der Abnahme.
