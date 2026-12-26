# Install / update CleanFrame with your own identity

CleanFrame release assets are **unsigned** and carry the maintainer's source identity — never install a widget signed by someone else. Give it *your* package/app id and sign it with your own `Tizen - Public` profile so future updates are in-place updates that keep your settings.

Simplest route from the official release asset:

1. Download `CleanFrame-0.9.0-public-unsigned.wgt` from the [CleanFrame releases](https://github.com/nthnclrk/CleanFrame/releases) (verify it against `SHA256SUMS`).
2. In `config.xml` inside the zip, change only the identity to your own SDK-generated 10-character package id, e.g.:

   ```xml
   <!-- before: <tizen:application id="nClrkHome1.FrameHome" package="nClrkHome1" required_version="5.0"/> -->
   <tizen:application id="Ab12Cd34Ef.CleanHome" package="Ab12Cd34Ef" required_version="5.0"/>
   ```

   (Any own 10-char alphanumeric package id works; the app id must start with it. Keep these ids for every future CleanFrame update.)
3. Install with Apps2Samsung; it re-signs the WGT with your `Tizen - Public` certificate:

   ```bash
   apps2samsung-cli install ./CleanFrame-0.9.0-ownid.wgt --tv <TV_IP> --tizen-cert public --yes
   ```

Later updates: repeat with the newer release asset and the same ids. The web-app data (`/opt/usr/home/owner/apps_rw/<pkg>/data`, including Local Storage) is kept, so wallpapers, layout and app list survive. First launch needs ~10 s until it is visible.

(Advanced: building from source with `scripts/font_assets.write_widget_archive(..., include_private=False, identity={...})` is the maintainer's recommended way for forks — see the CleanFrame docs.)
