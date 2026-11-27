# Krishna Story smart-link website

This repository is intended for the GitHub Pages site `https://aum121269-ind.github.io/`.

## Important before App Links can verify
1. Build and sign the Android app with a persistent release keystore.
2. Get the SHA-256 fingerprint of that exact signing certificate.
3. Replace `REPLACE_WITH_RELEASE_CERT_SHA256` in `.well-known/assetlinks.json` with the colon-separated uppercase fingerprint.
4. Enable GitHub Pages for this repository from **Settings → Pages → Deploy from a branch → main → /(root)**.
5. Verify `https://aum121269-ind.github.io/.well-known/assetlinks.json` is reachable directly over HTTPS with no redirect.

The site contains only a story-ID-to-original-URL map and a fallback page. It contains no app source, private notes, or user data.

Smart story URL format: `https://aum121269-ind.github.io/?story=<URL-encoded-story-id>`
