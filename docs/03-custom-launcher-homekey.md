# Make CleanFrame the Home app (Vetro custom launcher)

Vetro 0.7.9 has two launcher modes that exclude each other: its own launcher (`enabled`) and **custom launcher** (`customApp`), which hands Home to an app you installed. In custom mode Vetro runs its native dock headless, **claims the Home key at the compositor**, launches the custom app (`--home-launch <appId>`), kills Samsung Home and turns Autorun Smart Hub off.

```bash
# turn the Vetro launcher off first (if it was on)
curl -s -X POST http://<TV_IP>:8099/dock -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' -d '{"action":"disable"}'
# wait until GET /dock shows busy:false
# then enable CleanFrame as custom launcher
curl -s -X POST http://<TV_IP>:8099/dock -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' \
  -d '{"action":"enableCustom","appId":"Ab12Cd34Ef.CleanHome"}'
```

Verify with `GET /dock`: `mode: "custom"`, `customApp: "Ab12Cd34Ef.CleanHome"`, `running: true`, `error: null`. The dock log is `/home/owner/tvlauncher.log`.

- The custom app must be a user-installed app with a launcher entry, enabled.
- **Physical Home key** is the test that matters: from another app, pressing Home on the remote should show CleanFrame. (A named `XF86Home` sent through Vetro `/control` only logs `command Toggle` in custom mode — it does not prove the Home key path.)
- Rollback: `POST /dock {"action":"disableCustom"}` re-enables Samsung Home. Vetro's own launcher row (stored separately) stays available by enabling it again.
