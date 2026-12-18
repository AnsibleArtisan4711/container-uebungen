# Ausstattung für das Kubernetes-Labor

*Erstellt am 18.12.2026. Die Skripte wurden im Container geprüft; ein echter Kubernetes-Cluster wurde nicht aufgebaut.*

## Was du brauchst

| Was | Wofür |
|---|---|
| ein Linux-Rechner mit `python3`, `pip`, `bash` | alle Skripte |
| `pip install pyyaml kubernetes-validate` (Version 1.37.0 im Test) | Schema-Prüfung (alle Module) |
| Docker und `busybox-static` | Pod-Nachstellung (Modul 1), `docker compose config` (Modul 8) |
| optional: `cp1`, `w1`, optional `w2` (Linux-VMs, je 2 CPU, mindestens 2 GiB RAM, Annahme) am privaten Switch `Lab-K8s` (`10.80.0.0/24`) | ein echtes Labor (nicht aufgebaut) |

## Vorbereiten

1. Die Skripte laufen **ohne VMs und ohne Kubernetes**: `bash run_all.sh` im Kursordner (Docker muss laufen, sonst werden die Docker-Schritte übersprungen). Dateien liegen unter `/tmp/p26`; `lab_down` räumt am Ende auf.
2. Die Befehle `k8ssim ...` ersetzen `kubectl ...`; das Modell kennt nur einen kleinen Teil von Kubernetes.
3. Für ein echtes Labor wählst du in Modul 7 ein Werkzeug (kubeadm, k3s, kind oder minikube) und prüfst die Schritte in der Dokumentation; der Kurs liefert sie nicht.

## Testdaten

Alle Namen, Adressen, Secrets und Benutzer sind erfunden. Echte Secrets gehören nie in ein Repository.

## Aufräumen

`docker ps -a --filter label=p26` und `ls /tmp/p26` sollten nach den Läufen leer sein; `docker images` zeigt kein `p26/busybox:lab` mehr.
