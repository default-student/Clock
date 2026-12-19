# Fork releases

`.github/workflows/fork-release.yml` is the only workflow in this fork. Every other day (02:17 UTC on odd days) it checks upstream for a newer stable Fossify Clock release, merges it into the fork, records the upstream tag, and publishes a signed APK. A scheduled run builds only when it merged a new upstream release or when code changed since the source commit of the last fork release; workflow and documentation changes alone do not build. It also builds on pushes to `main` (except changes under `.github/`, Markdown files and `docs/`) and can be started with **Actions > Build and publish customized Fossify Clock > Run workflow**.

The fork owns `.github/workflows/`: the sync merges with `--no-commit`, then resets that folder to the fork's state, so upstream workflows never come back. If other files conflict, the run creates the marker branch `sync-conflict/<tag>`, fails once with instructions, and later runs skip that upstream release with a warning. To resolve, merge the upstream tag by hand, keep the fork's `.github/workflows/`, set `.github/upstream-release-tag` to the tag, push to `main`, and delete the marker branch.

Before the first release, add these repository Actions secrets:

- `CLOCK_KEYSTORE_BASE64`: base64-encoded fork-specific release keystore
- `CLOCK_KEYSTORE_PASSWORD`: keystore password
- `CLOCK_KEY_PASSWORD`: key password

Use the same keystore for every release so Android accepts later APKs as updates. The fork uses package ID `org.fossify.clock.fork`, so it installs beside the official app and has separate app data and alarms. Nothing is migrated automatically. To copy alarms and timers, use the official app's **Export alarms and timers**, then the fork's **Import alarms and timers**; settings and other app data remain separate.
