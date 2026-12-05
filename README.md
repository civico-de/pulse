![pulse: CiviCRM boot, jobs and queues, disk and updates are checked for an uptime monitor and the system status page](docs/handbook/images/cover.png)

# pulse

> **Status: beta.** The features are complete; details can still change between releases.

pulse is a CiviCRM extension that tells an uptime monitor whether a site is really alive. It adds a token-protected URL for Uptime Kuma, Nagios, Icinga or any other HTTP monitor. A successful answer means the web server, PHP, the CMS and CiviCRM booted, the database answered and, when the cron check is enabled, cron ran recently.

pulse also reports problems that are not outages as messages on CiviCRM's system status page, which the [herald](https://github.com/civico-de/herald) extension can alert on. Its status checks cover pending updates, stuck jobs and queues, failed payment webhooks, disk space, PHP fatal errors, broken CiviRules configuration and duplicate contacts. A host can report backups and other host-side jobs to pulse through a status file.

![CiviCRM System Status warning showing the number of possible duplicates, the threshold and a pair of contact IDs](docs/handbook/images/duplicate-warning.png)

pulse works on Standalone, Drupal and WordPress.

Documentation: https://civico-de.github.io/pulse/

## Requirements

The status checks need no other extension; alerts on them need herald. The supported CiviCRM and PHP versions are listed in `info.xml`.

## Install

Download the archive from the [releases page](https://github.com/civico-de/pulse/releases), unpack it into your extensions directory and enable it:

```bash
cv ext:enable pulse
```

A git checkout has no `vendor/` directory. Run `composer install --no-dev` in it first. Without it, every request fails once pulse is enabled.

## Example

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

![Pulse endpoint JSON with passing database, cron and system checks, and a skipped host status check](docs/handbook/images/endpoint-response.png)

## Documentation

- [Getting started](https://civico-de.github.io/pulse/)
- [Endpoint](https://civico-de.github.io/pulse/endpoint/): the request, the status codes and the checks behind the answer
- [Status checks](https://civico-de.github.io/pulse/monitor/): the messages pulse adds to the system status
- [Host status file](https://civico-de.github.io/pulse/host-status/): the JSON format through which a host reports its jobs
- [Reference](https://civico-de.github.io/pulse/reference/): settings and translations

## Development

The dev stack and every CI gate run in the [civikitchen](https://github.com/civico-de/civikitchen) Docker image. pulse needs its `vendor/` directory first, so run `composer install` (PHP 8.2 or later), then:

```bash
cd .docker
docker compose up -d     # CiviCRM on http://pulse-dev.localhost, admin/admin
docker compose exec -w /var/www/html/ext/pulse app ck ci        # every CI gate
docker compose exec -w /var/www/html/ext/pulse app ckphpunit    # the test suite alone
```

With a civikitchen checkout next to this repository, `../civikitchen/scaffold/ckup` does the `composer install` in the image, starts the stack on free host ports and prints its URL. `../civikitchen/scaffold/ckx ck ci` runs a command in it.

The tests install themselves into a separate test database, so the dev site stays untouched. CI runs the same gates on the same image. The coverage floor is `coverage.minimum` in `civikitchen.yaml`.

The German translation of the message titles and details lives in `l10n/de_DE/LC_MESSAGES/pulse.po`. CiviCRM reads only the compiled catalogue, so recompile it in that directory after every edit:

```bash
msgfmt --statistics -o pulse.mo pulse.po
```

To see a failing check on a dev site, run the demo seed:

```bash
cv scr demo/seed.php
```

It creates two marked contacts that share one address and makes the `pulse_duplicates` message appear. To do so, it lowers the duplicate threshold to 1 and widens the window to 3650 days. Running it again reuses both contacts. It prints JSON that names the message and its expected severity.

## License and support

AGPL-3.0-or-later. © civico GmbH. See [LICENSE.txt](LICENSE.txt). Report bugs in the [issue tracker](https://github.com/civico-de/pulse/issues). Report security issues by email to security@civico.de, not in a public issue; see [SECURITY.md](SECURITY.md).
