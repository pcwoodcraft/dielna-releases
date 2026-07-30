# AGENTS.md — Dielňa releases (APK distribution)

Public repo that distributes the workshop app (`../sledovanie-hodin/`) to
devices: `version.json` on GitHub Pages + APKs as GitHub Release assets.
The in-app update checker on every workshop device reads
https://pcwoodcraft.github.io/dielna-releases/version.json — mistakes here
break updates for all devices.

## Iron rules

- **Never edit `version.json` by hand.** It is written only by the
  **Publish release** workflow (`.github/workflows/publish-release.yml`),
  which downloads the APK from EAS, computes MD5/SHA-256/size, creates the
  Release, and commits `version.json` — the checker validates all of these.
- **`versionCode` only ever increases.** Never publish a downgrade.
- **APK files never go into git history** — Release assets only.
- Publishing is manual: Actions → Publish release with `eas_build_id`,
  `version`, `versionCode` (must match `app.json` in `sledovanie-hodin`).
  Requires the `EXPO_TOKEN` repo secret.
- `apkUrl` in `version.json` must start with
  `https://github.com/pcwoodcraft/dielna-releases/releases/download/` —
  the app rejects other prefixes.

## Communication

Respond in **Slovak**; Peter is not a professional developer.
