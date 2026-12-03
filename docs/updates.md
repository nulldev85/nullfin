# Updating Nullfin from the original Remux project

The goal is to keep Nullfin close enough to Remux that updates remain routine. Community changes should be small, focused, and easy to test on their own.

## Before starting

1. Make sure the current community build is healthy.
2. Back up any test data you care about.
3. Read the incoming Remux release notes and note database migrations or configuration changes.

## Bring in the changes

```sh
git fetch --no-tags upstream refs/tags/v0.42.1:refs/remotes/upstream/v0.42.1
git switch -c claude/nullfin-remux-0.42.1
git merge --no-ff upstream/v0.42.1
```

The local remote named `upstream` should point to `https://github.com/lostb1t/remux.git`. Choose the intended stable tag for each update; do not import a moving development branch by accident. Keep upstream tags out of the fork's release-tag namespace so a Nullfin release can point to the integrated fork commit.

Resolve conflicts in favor of current Remux behavior first, then reapply the smallest community-specific change needed. Avoid copying whole files when a narrow edit will do.

## Check the result

```sh
cargo fmt --all -- --check
cargo test --workspace
```

Also build the container and check these by hand:

- A fresh setup can create an admin account.
- Existing data opens without a new setup prompt.
- Add-ons load and can return a playable stream.
- A Jellyfin client can sign in, browse, and start playback.
- Restarting the container keeps settings and users.

Publish a new image only after those checks pass. Keep the previous working tag available so a rollback is straightforward.

## Remux v0.42.1 integration

This update imports the stable v0.40–v0.42.1 changes. v0.42.1 is v0.42.0 plus six upstream security fixes: disabled accounts can no longer sign in or keep using tokens; private playlists, account updates and play sessions stay with their own user; only the user or an admin can change that user's avatar or display preferences; playlist edits only remove entries of the playlist being edited; and an image tag is never fetched as a URL. Upgrading is recommended for every server.

Other upstream changes include a per-user Watchlist library and watchlist collection rule, an Upcoming library, remembered audio/subtitle languages per user, stream-group ranking and an on/off switch, an admin-forced default library order, admin-set 4K device support, bitrate-aware version choice, add-on trailers in every client, embedded subtitle fonts served as attachments, automatic enabling of new IPTV channels, IntroDB recap/outro segments, and folded cache-cleanup tasks. The server now reports Jellyfin 12.4 and the bundled jellyfin-web moves to v12.4. Upstream CI now builds tests with `-D warnings`; Nullfin keeps testing all four library crates under that flag.

Nullfin retains its branding, empty-provider local-library search fallback, configurable provider deadline, tolerant add-on import, full source-picker list, deferred initial probes, score labels, file sizes and credential redaction. Upstream's new version-target and running-release lookup in PlaybackInfo now runs after the source-picker compatibility step, so a picker that sends the item ID as the source still receives the full version list, while a release that is already playing stays selected. Initial probes are skipped only when no specific source remains after both steps. Nullfin's own versioned release workflow is kept in place of upstream's one-off 0.42.1 hotfix workflow. The optional Remux Web client is pinned to the asset and SHA256 published with the stable v0.42.1 server release.

New migrations add per-user audio/subtitle language columns and indexes, the Watchlist smart collection, and the Clean Cache Directory daily trigger (removing the old image/subtitle cache tasks). Data migrations reset stored resume positions for live-TV channels and programs to 0, convert trailers from bare YouTube ids to typed entries, and turn empty descriptions into NULL. Any active data change outside those expected migrations must block the upgrade. Back up the complete volume and retain the old image; an image downgrade alone does not undo schema changes.

Each Docker architecture retains the existing v0.33 upgrade smoke and now also upgrades a v0.39 database, replacing the v0.37 run. Release notes start from v0.39.0.

## Remux v0.39.0 integration

This update imports the stable v0.38–v0.39 changes: merged concurrent add-on search, library and WebDAV performance improvements, watchlist/ignore state, iOS music seeking, browser live-TV compatibility, saved device capabilities, redacted server logs, and an optional Remux Web client alongside Jellyfin Web. The optional web client is pinned to the asset and SHA256 published with the stable v0.39.0 server release.

Nullfin retains its branding, empty-provider local-library search fallback, configurable provider deadline, tolerant add-on import, full source-picker list, deferred initial probes, score labels, file sizes and credential redaction. Upstream's explicit probe outcome now controls RemuxDB submissions; selected-source playback still runs its normal probes and policy checks.

New migrations add local-music indexing fields and watchlist/ignore columns. Upstream also removes obsolete bundled Monochrome/SpotiFLAC presets or converts operator-supplied manifests to Eclipse. Check the private preflight migration result before deployment; any active data change outside those expected migrations must block the upgrade. Back up the complete volume and retain the old image; an image downgrade alone does not undo schema changes.

Each Docker architecture retains the existing v0.33 upgrade smoke and additionally upgrades a v0.37 database. Both runs check users, settings, add-ons, library favorites, play counts, resume positions, real selected-source bytes, restart, fresh setup, the dashboard and both web clients. The full Rust test suite and all desktop/server packaging checks remain enabled.

## Remux v0.37.0 integration

This update includes the intervening v0.34–v0.37 stable changes, including source selection and fallback fixes, subtitle matching, stream filters, extensionless HLS handling, collection fixes, and provider-credential redaction. The container moves to Jellyfin FFmpeg 8 and jellyfin-web v12.1.

Nullfin keeps its branding, empty-provider search fallback, configurable provider timeout, unreachable-addon import handling, source-picker compatibility, score labels, and filename/size metadata. Upstream's cached concurrent manifest loading replaces the old local-only runtime loading so its resource restrictions and recovery behavior remain effective. Listing the dashboard does not re-fetch manifests. The provider timeout includes manifest recovery and stream retrieval; score labels use the redacted provider metadata from the effective selected source.

The upstream migrations add device 4K capability, subtitle-extraction and scan-probe settings, and a date index. They invalidate disposable stream rows, which are fetched again from add-ons, while retaining library records and watch state. Upstream also handles the corrected checksum of an already-applied deduplication migration. Back up the database before upgrading; restoring the old image alone does not undo schema changes.

Every container architecture now runs `scripts/smoke-container.py` before its digest is included in a published tag. The check creates a disposable v0.33.0 database, signs in, installs a local fixture add-on, saves a library favorite, and verifies actual selected-source bytes. It upgrades that data to the candidate image and checks login, settings, content, favorite, add-on, playback and restart persistence. A separate empty volume checks fresh setup and both web UIs. No operator data, external media provider or production credentials are used. Server/SDK/utils/macros tests and desktop/dashboard builds remain part of release validation.
