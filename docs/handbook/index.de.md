---
title: pulse
---

# pulse

![pulse: Start von CiviCRM, Jobs und Queues, Speicherplatz und Updates werden für einen Uptime-Monitor und die Systemstatus-Seite geprüft](images/cover.png)

> **Status: Beta.** Der Funktionsumfang steht; Einzelheiten können sich zwischen Releases noch ändern.

pulse sagt einem Uptime-Monitor, ob eine CiviCRM-Site wirklich lebt. Die Extension stellt eine tokengeschützte URL bereit, die Uptime Kuma, Nagios, Icinga oder jeder andere HTTP-Monitor abfragen kann. Eine erfolgreiche Antwort beweist mehr als eine statische Seite. Webserver, PHP, das CMS und CiviCRM sind gestartet, die Datenbank hat geantwortet, und bei aktivierter Cron-Prüfung ist Cron vor Kurzem gelaufen.

pulse meldet auch Probleme, die keine Ausfälle sind, als Meldungen auf der Seite Systemstatus von CiviCRM. Seine Status-Checks erfassen ausstehende Updates, hängende geplante Jobs und Queues, fehlgeschlagene Payment-Webhooks, knappen Speicherplatz, fatale PHP-Fehler, eine defekte CiviRules-Konfiguration, doppelte Kontakte und Backups auf dem Host.

pulse läuft unter Standalone, Drupal und WordPress. Die URL wird über das Menüsystem von CiviCRM registriert, daher braucht kein CMS eine zusätzliche Einrichtung.

## Voraussetzungen

Die Status-Checks benötigen keine weitere Extension. Für eine Benachrichtigung, sobald eine Meldung erscheint, installieren Sie [herald](https://civico-de.github.io/herald/de/), dessen Check-Monitor den Systemstatus liest. Die unterstützten Versionen von CiviCRM und PHP stehen in der `info.xml` der Extension.

## Installation

Laden Sie das Release-Archiv von der [Release-Seite](https://github.com/civico-de/pulse/releases) herunter, entpacken Sie es in das Extension-Verzeichnis Ihrer CiviCRM-Installation und aktivieren Sie die Extension:

```bash
cv ext:enable pulse
```

## Erste Schritte

Führen Sie die folgenden Befehle bei der Ersteinrichtung im Verzeichnis Ihrer CiviCRM-Site aus. Ersetzen Sie `example.org` durch Ihre Domain. Beide Befehle verwenden dasselbe Token für die Einrichtung und die erste Abfrage.

```bash
pulse_token="$(openssl rand -hex 24)"
cv api4 Setting.set +v pulse_token="$pulse_token" --out=none
curl -i -H "X-Pulse-Token: $pulse_token" https://example.org/civicrm/pulse
```

Tragen Sie dieselbe URL und denselben Header-Wert im Monitor ein. HTTP 200 bedeutet, dass die aktivierten Prüfungen erfolgreich waren. Bei HTTP 403 fehlt das Token in der Anfrage oder es ist falsch. Bei HTTP 503 ist eine Prüfung fehlgeschlagen oder in pulse ist kein Token hinterlegt.

![JSON-Antwort von Pulse mit erfolgreichen Datenbank-, Cron- und Systemprüfungen und übersprungener Host-Status-Prüfung](images/endpoint-response.png)

Standardmäßig schlägt der Endpunkt fehl, wenn Cron 60 Minuten lang nicht gelaufen ist. Für eine längere Pause setzen Sie die Grenze in Minuten:

```bash
cv api4 Setting.set +v pulse_max_cron_age=120
```

Behandeln Sie das Token wie jede andere Zugangsinformation. Verwenden Sie HTTPS und tauschen Sie das Token aus, wenn es bekannt geworden ist. pulse vergleicht es in konstanter Zeit. Steht die Site hinter einem Reverse Proxy, der nur bekannte Adressen zulässt, behalten Sie diese Einschränkung bei. Das Token ist eine zweite Schutzschicht, kein Ersatz.

## Wie es weitergeht

- [Endpunkt](endpoint.md) beschreibt die Anfrage, die Statuscodes und die Checks hinter der Antwort.
- [Status-Checks](monitor.md) listet die Meldungen auf, die pulse zum Systemstatus beisteuert.
- [Host-Status-Datei](host-status.md) dokumentiert die Datei, über die ein Host Backups und andere Jobs auf dem Host meldet.
- [Referenz](reference.md) listet alle Einstellungen auf und erklärt die Übersetzungen.
