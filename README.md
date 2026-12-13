# GG-241.github.io

Serves only what must live at the root of `gg-241.github.io`:

- `.well-known/apple-app-site-association`: lets iOS open
  `https://gg-241.github.io/SmartPenny-Website/c/…` links (Lucky Penny QR codes
  and shared links) in the app (Universal Links). Team `382V78AW95`, bundle
  `com.luckypenny.app`.
- `.well-known/assetlinks.json`: the same for Android (App Links). Create it from
  `assetlinks.json.template` with the Play App Signing and upload key SHA-256
  fingerprints.
- `index.html`: redirects to the site, which lives in the `SmartPenny-Website` repo.

`.nojekyll` keeps GitHub Pages from dropping the `.well-known` folder.

Check after publishing:

    curl -sI https://gg-241.github.io/.well-known/apple-app-site-association
    curl -s https://app-site-association.cdn-apple.com/a/v1/gg-241.github.io
