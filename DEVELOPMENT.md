# Miles Mod Manager

Miles's Lethal Company mod manager, a GPL fork of Gale (Tauri v2: Rust in `src-tauri/`, SvelteKit + Svelte 5 in `src/`).
Lethal Company only. It installs mods from Thunderstore and from Miles's site (https://sleepymiles.github.io/miles-lc-mods/, repo `SleepyMiles/miles-lc-mods`).
Miles doesn't code: explain results in plain words, not code.

## Releasing (all automatic on GitHub)

1. Make the change, and add an entry at the top of `CHANGELOG.md`.
2. Bump the number in `VERSION` (for example 1.0.12 → 1.0.13).
3. Commit and push to `main`.

`.github/workflows/release.yaml` runs when `VERSION` changes on `main`. It builds the Windows NSIS installer, signs the
update file with the `TAURI_SIGNING_PRIVATE_KEY` secret, and publishes release `v<version>` with `latest.json`.
Everyone's app then offers the update. Nothing is built on Miles's PC. A build takes about 15–20 minutes. Check
`gh api repos/SleepyMiles/SleepyMiles-Mod-Manager/releases/tags/v<version>` for the assets, including `latest.json`.

Never commit the updater private key. Miles keeps a copy outside the repo.

## Things that must not change

- `identifier` `com.sleepymiles.modmanager` in `src-tauri/tauri.conf.json`. It's where profiles, settings and the GitHub login live.
- Updater `pubkey` and endpoint in `tauri.conf.json`. Changing them breaks auto-update for everyone.
- `productName` "Miles" and `mainBinaryName` "Miles" (the desktop shortcut and exe are both "Miles").
- `src-tauri/installer-hooks.nsh` moves old "SleepyMiles Mod Manager" installs over. Keep it.

## Where things are

- `src-tauri/src/thunderstore/backend.rs`: the two mod sources (Thunderstore + `Backend::SleepyMiles` = Miles's site).
- `src-tauri/src/site_upload.rs` + `src/routes/upload/+page.svelte`: the upload page. "Send logs to Miles" is for everyone.
  "Publish a mod" needs GitHub login, and only the `SleepyMiles` account is accepted.
- `src-tauri/src/send_logs.rs`: zips the logs and posts them to a Discord webhook. The webhook comes base64'd from the site's
  `docs/app-config.json`, so it can be changed there without an app update.
- `src-tauri/src/storage.rs`: Free up space. Mods are hard-linked from the cache into profiles, so sizes count real freed bytes.
- `src-tauri/src/config_cleanup.rs`: Unused config. Read its header comment before changing the rules. LethalLevelLoader
  only binds dungeon/moon sections after a lobby loads, and SoundAPI sound packs have no DLL.
- `design/`: the app icon (`miles_icon.py`, `miles-icon-1024.png`). Regenerate app icons with `pnpm tauri icon design/miles-icon-1024.png`,
  then delete `src-tauri/icons/android` and `src-tauri/icons/ios`.

## Checks

- `cd src-tauri && cargo test --lib`. `config::bepinex::tests::check_from_string` also fails in unmodified Gale, so ignore it.
- The frontend build fetches inlang plugins from cdn.jsdelivr.net. If that's blocked, the GitHub build still works.
