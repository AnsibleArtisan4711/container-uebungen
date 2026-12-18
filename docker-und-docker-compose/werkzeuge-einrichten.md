# Labor und Werkzeuge einrichten

*Erstellt am 18.12.2026. Ausgeführt im Cloud-Container; Docker Desktop, Podman und Docker Hub wurden dort nicht genutzt.*

## Rechner

Ein Linux-Rechner (Debian 12 oder Ubuntu 24.04) mit root-Rechten oder Mitgliedschaft in der Gruppe `docker`. Eine virtuelle Maschine genügt.

## Pakete

```bash
sudo apt update
sudo apt install docker.io docker-compose-v2 busybox-static docker-registry curl
docker version --format 'Client {{.Client.Version}}, Server {{.Server.Version}}'
docker compose version --short
```

*Erwartet im Test:* Docker Engine 29.10.1 und Compose-Plugin 5.8.1. Die Paketnamen hängen von der Distribution ab; bei Docker-Paketen von docker.com heißt das Compose-Plugin `docker-compose-plugin`. Für Modul 07 optional `sudo apt install podman`.

## Basis-Image

Weil Docker Hub nicht erreichbar sein muss, erzeugen alle Skripte ein kleines Image `p25/busybox:lab` aus `busybox-static` (Beschreibung in Modul 01).

## Aufräumen

`docker ps -aq --filter label=p25 | xargs -r docker rm -f`, dann `docker volume rm` und `docker network rm` für Reste mit dem Label `p25`, zuletzt `docker rmi p25/busybox:lab`.
