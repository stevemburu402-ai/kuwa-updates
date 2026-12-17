# Kuwa updates

This repository holds only what Kuwa needs to tell people about new versions. The app's source code lives elsewhere and stays private.

- `version.json` is the file every Kuwa (3.22 and later) reads about once a day when the phone is online.
- Each version's signed APK is attached to a release, for example `releases/download/v3.22/Kuwa-3.22.apk`.

## Shipping a new version

Push a branch named `ship/<version>` (for example `ship/3.23`) that holds `Kuwa-<version>.apk`, the new `version.json` and `.github/workflows/ship.yml`. The workflow creates the release with the APK, checks the download works, and only then copies `version.json` to `main`, so nobody is prompted before the file is ready.

## version.json fields

| Field | Meaning |
|---|---|
| `versionCode` | Must be higher than the installed app's code for a prompt to show. |
| `versionName` | Shown to the user, e.g. "3.23". |
| `url` | HTTPS link to the signed APK. |
| `notes` | One or two lines on what's new. |
| `minCode` | Installs older than this can't press Later (urgent fixes). 0 = never forced. |
| `feed` | Optional new HTTPS address for version.json, to move the update source. |
