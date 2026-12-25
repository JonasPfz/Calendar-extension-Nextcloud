# Mitarbeiten

Dieses Repository ist die zentrale Stelle für die App „Kalender-Planung“. Das frühere Repository
unter `RalfPfitzner/Calendar-extension-Nextcloud` wird archiviert.

## Ablauf

1. Für jede Änderung einen eigenen Branch anlegen, nicht direkt auf `main` arbeiten.
2. Pull Request gegen `main` in diesem Repository öffnen.
3. Der Check **Gate** muss grün sein. Er fasst alle Jobs aus `ci.yml` zusammen.
4. Gemergt wird per Squash oder Rebase, die History bleibt linear.

## Lokal prüfen

Die Befehle stehen in [`README.md`](README.md). Vor dem Push mindestens `composer test:unit` und
`npm run build` laufen lassen.

## Sicherheit

Schwachstellen bitte nicht als Issue melden, sondern wie in [`SECURITY.md`](SECURITY.md) beschrieben.

## Releases

Ein Release entsteht aus einem Versions-Tag `v*`. Die Schritte stehen in
[`docs/REPO-EINSTELLUNGEN.md`](docs/REPO-EINSTELLUNGEN.md); Tags setzen nur die Besitzer des Repositorys.
