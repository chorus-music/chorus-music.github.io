# chorus-music.github.io

Static GitHub Pages site for [Chorus](https://chorus-music.github.io/) — serverless, audiophile-grade peer-to-peer personal music library and streaming for macOS & Android.

## Pages & Manifests

- `/` (`index.html`) — Chorus landing page with direct macOS (`.dmg`) and Android (`.apk`) release links.
- `/get` (`get/index.html`) — Cross-device download and 3-step setup page with automatic platform detection.
- `/join` (`join/index.html`) — Zero-server group invite handoff (`#fragment` stays strictly client-side; never logged or transmitted).
- `/.well-known/assetlinks.json` — Android App Links manifest for `app.chorus.android` (`.nojekyll` at repo root prevents GitHub Pages from stripping `.well-known/`).

## Updating the Android Release SHA-256 Fingerprint

Extract your release keystore SHA-256 fingerprint (`keytool -list -v -keystore release.jks -alias chorus | awk '/SHA256:/ {print $2}'`), replace the entry in `.well-known/assetlinks.json`, and push to `main`:

```sh
jq --arg fp "AA:BB:..." '.[0].target.sha256_cert_fingerprints = [$fp]' .well-known/assetlinks.json > tmp && mv tmp .well-known/assetlinks.json
```
