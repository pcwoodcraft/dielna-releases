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

## Git checkpoints

- After a user-approved write task, review the diff and run relevant checks.
- Work on a `codex/*` or `agent/*` branch.
- Commit only files from the current task, then push with
  `git push -u origin HEAD` when the branch cannot deploy production.
- Never automatically push `main` or `master`, force-push, create tags, merge,
  publish a release, or deploy.
- Do not commit or push a read-only audit, failed checks, incomplete work, or
  unrelated changes; report the exact reason.
