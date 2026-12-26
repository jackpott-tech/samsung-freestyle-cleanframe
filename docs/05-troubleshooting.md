# Troubleshooting

## CleanFrame / Home key

- **Home key does nothing / shows Samsung Home** — check `GET /dock` has `mode: "custom"` and `customApp` set; the headless dock must be running. Don't trust `/control` `XF86Home` for this test; use the physical remote.
- **Custom app list empty or app not selectable** — only user-installed, enabled apps with a launcher entry qualify.
- **CleanFrame shows a tile but the app fails** — e.g. stock YouTube is disabled; add TizenTube instead.
- **CleanFrame update lost settings** — it didn't: same package/app id + same author certificate keeps `/opt/usr/home/owner/apps_rw/<pkg>/data`. Different id or certificate starts fresh.

## General Tizen notes

- `sdb shell` on this TV returned no output; use Vetro's root `/exec` (or its dashboard) for shell access.
- Tizen's busybox has `curl` but no `wget`, `timeout`, `nc`. Use bash `read -t` and `/dev/tcp` for timeouts/network tests.
- A cold boot clears `/tmp`; persist anything you need at boot as a Vetro plugin or inside the app that needs it.
- Keep `Host PC IP` at your PC while installing with Apps2Samsung. Switching it to `127.0.0.1` (needed only by TizenBrew) stops PC-side SDB installs until you switch back.
