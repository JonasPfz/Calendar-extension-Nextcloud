# Sicherheitsrichtlinie

## Unterstützte Versionen

Nur die jeweils neueste veröffentlichte Version bekommt Sicherheitsfixes.

## Lücke melden

Dieses Repository ist ein Fork für Beiträge. Veröffentlicht wird die App im Original
[RalfPfitzner/Calendar-extension-Nextcloud](https://github.com/RalfPfitzner/Calendar-extension-Nextcloud).
Sicherheitslücken bitte dort melden, **nicht** als öffentliches Issue, sondern über den
Reiter „Security“ des Originals.

Hilfreich sind: betroffene Version, was ein Angreifer erreicht (z. B. Zugriff auf
fremde Kalendertermine), und Schritte zum Nachstellen.

## Im Scope

- Zugriff auf Termine oder Planungsfelder ohne passende Kalenderrechte
- Cross-Site-Scripting über Planungsfelder
- fehlende CSRF-Prüfung bei schreibenden Aktionen
- Admin-Einstellungen, die ohne Admin-Rechte änderbar sind

## Nicht im Scope

Lücken in Nextcloud selbst oder in der Kalender-App bitte an Nextcloud melden.
