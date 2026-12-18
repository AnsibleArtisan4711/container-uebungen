# Ausstattung für das Labor Podman und Container-Sicherheit

*Erstellt am 18.12.2026. Die Skripte wurden im Container als `root` geprüft, nicht in Hyper-V.*

## Was du brauchst

| Was | Wofür |
|---|---|
| ein Wegwerf-Linux-Rechner (Ubuntu 24.04 im Test), `root` | alle Module |
| Pakete `podman`, `buildah`, `skopeo` (im Test 4.9.3, 1.33.7, 1.13.3), `busybox` (statisch), `passwd` (`useradd`, `su`) | Module 1 bis 8 |
| `slirp4netns` und `/dev/net/tun` | Rootless-Netzwerk (Modul 2, im Test nicht nutzbar) |
| optional: Hyper-V-VM `pod01` | echtes Labor, im Kurs nicht aufgebaut |

## Vorbereiten

1. `sudo apt install podman buildah skopeo busybox-static`. Das Skript baut aus `busybox` das Image `localhost/bb:1`; es braucht keine Registry.
2. Alle Skripte nacheinander: `sudo bash run_all.sh` im Kursordner. **Achtung:** `lab_down` entfernt am Ende **alle** Container, Pods, Volumes und Images des Systems und den Benutzer `rl1`.
3. Starte während der Läufe keine eigenen `sleep`-Prozesse (Modul 2 liest den Prozess mit `ps -C sleep`).

## Testdaten

Alle Namen, Daten und Images sind erfunden und gelten nur im Labor.

## Aufräumen

Prüfe nach den Läufen: `podman ps -a`, `podman images` (leer), `id rl1` (muss fehlen), `ls /tmp/p53` (muss fehlen).
