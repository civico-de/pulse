---
title: pulse
---

# pulse

![pulse: CiviCRM boot, jobs and queues, disk and updates are checked for an uptime monitor and the system status page](images/cover.png)

> **Status: beta.** The features are complete; details can still change between releases.

pulse tells an uptime monitor whether a CiviCRM site is really alive. It adds a token-protected URL that Uptime Kuma, Nagios, Icinga or any other HTTP monitor can poll. A successful answer proves more than a static page could. The web server, PHP, the CMS and CiviCRM booted, the database answered, and, when the cron check is enabled, cron ran recently.

pulse also reports problems that are not outages as messages on CiviCRM's system status page. Its status checks cover pending updates, stuck scheduled jobs and queues, failed payment webhooks, low disk space, PHP fatal errors, broken CiviRules configuration, duplicate contacts and host-side backups.

pulse works on Standalone, Drupal and WordPress. It registers its URL through CiviCRM's own menu system, so no CMS needs extra setup.

## Requirements

The status checks need no other extension. To be alerted when a message appears, install [herald](https://civico-de.github.io/herald/), whose check monitor reads the system status. The supported CiviCRM and PHP versions are listed in the extension's `info.xml`.

## Install

Download the release archive from the [releases page](https://github.com/civico-de/pulse/releases), unpack it into your CiviCRM extensions directory and enable it:

```bash
cv ext:enable pulse
```

## First steps

For a new installation, run these commands from your CiviCRM site directory.
Replace `example.org` with your site. The same token configures pulse and
authenticates the first request.

```bash
pulse_token="$(openssl rand -hex 24)"
cv api4 Setting.set +v pulse_token="$pulse_token" --out=none
curl -i -H "X-Pulse-Token: $pulse_token" https://example.org/civicrm/pulse
```

Configure your monitor with the same URL and header value. HTTP 200 means
the enabled checks passed. HTTP 403 means the supplied token is missing or
incorrect. HTTP 503 means a check failed or pulse has no configured token.

![Pulse endpoint JSON with passing database, cron and system checks, and a skipped host status check](images/endpoint-response.png)

By default, the endpoint fails when cron has not run for 60 minutes. To allow a longer gap, set the limit in minutes:

```bash
cv api4 Setting.set +v pulse_max_cron_age=120
```

Treat the token like any credential. Use HTTPS, and rotate the token if it leaks. pulse compares it in constant time. If the site sits behind a reverse proxy that admits only known addresses, keep that restriction. The token is a second layer, not a replacement.

## Where to go next

- [Endpoint](endpoint.md) describes the request, the status codes and the checks behind the answer.
- [Status checks](monitor.md) lists the messages pulse adds to the system status.
- [Host status file](host-status.md) documents the file through which a host reports backups and other host-side jobs.
- [Reference](reference.md) lists every setting and explains the translations.
