# stundenplan.maxfettinger.com

The website of the iPhone app Stundenplan: the start page, Support, Datenschutz (privacy policy) and Impressum, in German and English. App Store Connect links to the support and privacy pages.

Plain Hugo, no theme: `layouts/` and `assets/css/main.css`, in the app's look (the app's `docs/design/MASTER.md`). The fonts in `static/fonts/` are the app's, unmodified, under the SIL Open Font License (the licences lie beside them). The operator's name, town and email are `params` in `hugo.toml`.

```bash
hugo server
```

Every push to `main` builds and publishes the site through GitHub Pages (`.github/workflows/pages.yml`). The custom domain is set in the repository's Pages settings, and Cloudflare's DNS has `stundenplan` as a CNAME to `maxfettinger.github.io`, DNS only.

The favicons (`static/favicon-32.png`, `favicon-192.png`, `apple-touch-icon.png`) are the app's light icon, exported from the app's Icon Composer document (`app/ios/Runner/AppIcon.icon`) with Icon Composer's `ictool` (`--export-image --platform iOS --rendition Default --width 1024 --height 1024 --scale 1`) and scaled down; the touch icon lies on the paper colour `#fafaf9`, since iOS shows transparency as black. Export them again when the app icon changes.
