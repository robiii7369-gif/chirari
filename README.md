# ちらり Chirari: learn Japanese at a glance

Prototype for PBE II (Advanced) Mid-Term 2.

- **Web app:** `index.html`
- **Android app:** `android/`, with a real home-screen widget that shows one work or daily-life word every hour
- **APK download:** built automatically by GitHub Actions on every change, published as `chirari.apk` on the Releases page of the public [chirari-updates](https://github.com/robiii7369-gif/chirari-updates) repo

Words: 230 (Konbini & Retail, Hotel, Factory, Daily Life) with meanings in English, Vietnamese, Burmese and Nepali. Non-English text is a draft waiting for native-speaker checks.

## How updates reach phones

This repo is private. Phones can't download from a private repo, so on every change to `main` the workflow copies what phones need to the public `chirari-updates` repo:

- `index.html` (the app screens and the word list) to its `main` branch: phones pick it up the next time the app opens
- `chirari.apk` and `version.json` to its `apk` release: the app shows an "Update" button when the version number goes up

The copy uses the `UPDATES_TOKEN` Actions secret: a fine-grained personal access token with "Contents: Read and write" on `chirari-updates` only, no expiry.
