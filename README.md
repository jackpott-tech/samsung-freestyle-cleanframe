# Samsung The Freestyle (1st gen) – CleanFrame home screen guide

Turning the **Samsung The Freestyle** (`SP-LSP3BLAXXE`, Tizen 6.5.0) into a clean photo-background home screen with **CleanFrame** — photo wallpaper, clock and up to nine app tiles — using **Vetro 0.7.9's custom launcher mode** so the physical Home key opens CleanFrame. Includes **ARD Mediathek, ZDF and ARTE**.

> Unofficial community guide. **CleanFrame** is by **nthnclrk** — official project and releases: [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame) (MIT). **Vetro** is by **andrearicci93** — [andrearicci93/vetro](https://github.com/andrearicci93/vetro) (MIT). Use at your own risk.

**Tested with:** CleanFrame 0.9.0, Vetro 0.7.9, Tizen 6.5.0 / firmware `T-KSU2EPWWC-1722.0`.

## What you get

- CleanFrame as the **Home app** (Vetro runs its native dock headless, claims the Home key at the compositor and launches CleanFrame; Samsung Home stays off the Home key)
- CleanFrame updated **in place** with your own package/app id and `Tizen - Public` signature — settings survive updates
- Home row e.g. **Netflix · TizenTube · Jellyfin · Spotify · ARD Mediathek · ZDF · ARTE** (max 9)
- Samsung-Store Mediatheken added to the row

## In this repo

1. [Prerequisites, signing & Vetro API pairing](docs/01-prerequisites.md)
2. [Install / update CleanFrame with your own identity](docs/02-install-and-update.md)
3. [Make CleanFrame the Home app (Vetro custom launcher)](docs/03-custom-launcher-homekey.md)
4. [Home screen, apps, ARD/ZDF/ARTE, advanced prefs](docs/04-home-screen-and-mediatheken.md)
5. [Troubleshooting](docs/05-troubleshooting.md)

## Guide series

This is one of four focused guides for the **Samsung The Freestyle (1st gen)**:

- https://github.com/jackpott-tech/samsung-freestyle-vetro — Vetro, root, API, debloat
- https://github.com/jackpott-tech/samsung-freestyle-tailscale-jellyfin — Tailscale + Jellyfin
- https://github.com/jackpott-tech/samsung-freestyle-tizentube — TizenTube instead of stock YouTube
- https://github.com/jackpott-tech/samsung-freestyle-cleanframe — CleanFrame home screen & Mediatheken

## Credits

- **CleanFrame** — [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame) (MIT)
- **Vetro** (custom launcher mode) — [andrearicci93/vetro](https://github.com/andrearicci93/vetro) (MIT)
- **Apps2Samsung** — [Apps2Samsung/Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) (GPL-3.0) · [apps2samsung.com](https://apps2samsung.com)
- ARD Mediathek, ZDF, ARTE — ARD / ZDF / ARTE, distributed via Samsung's TV App Store
- TizenTube (recommended tile) — [reisxd/TizenTube](https://github.com/reisxd/TizenTube) (GPL-3.0)

See [CREDITS.md](CREDITS.md). Documentation under MIT ([LICENSE](LICENSE)). No affiliation with Samsung, CleanFrame or the broadcasters.
