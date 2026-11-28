# Sicherheitsrichtlinie

## Unterstützte Versionen

Nur die jeweils neueste veröffentlichte Version bekommt Sicherheitsfixes.

## Lücke melden

Bitte **nicht** als öffentliches Issue, sondern über
[GitHub Private Vulnerability Reporting](https://github.com/JonasPfz/Calendar-extension-Nextcloud/security/advisories/new)
(Reiter „Security“ → „Report a vulnerability“). Die Meldung ist nur für die
Maintainer sichtbar.

Hilfreich sind: betroffene Version, was ein Angreifer erreicht (z. B. Zugriff auf
fremde Kalendertermine), und Schritte zum Nachstellen.

Rückmeldung innerhalb von 7 Tagen, Einschätzung innerhalb von 30. Das ist ein
ehrenamtlich gepflegtes Projekt, keine Firma mit Bereitschaftsdienst.

## Im Scope

- Zugriff auf Termine oder Planungsfelder ohne passende Kalenderrechte
- Cross-Site-Scripting über Planungsfelder
- fehlende CSRF-Prüfung bei schreibenden Aktionen
- Admin-Einstellungen, die ohne Admin-Rechte änderbar sind

## Nicht im Scope

Lücken in Nextcloud selbst oder in der Kalender-App bitte an Nextcloud melden.
