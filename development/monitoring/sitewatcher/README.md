# SiteWatcher

[SiteWatcher](https://github.com/NikKurkov/sitewatcher) checks website
availability, response times, TLS certificates, and domain expiry.

From this directory, run:

```sh
docker compose up -d --wait
docker compose exec web sitewatcher setup
```

Open http://127.0.0.1:8642 and sign in. Set `SITEWATCHER_PORT` to change the
loopback port. Keep the shared `sitewatcher-data` volume across upgrades.
