# stundenplan.maxfettinger.com

The website of the iPhone app Stundenplan: the start page, Funktionsweise (how the app works), Support, Datenschutz (privacy policy) and Impressum, in German and English. These are the support and privacy addresses App Store Connect asks for.

Plain Hugo, no theme: `layouts/` and `assets/css/main.css`, in the app's look (the app's `docs/design/MASTER.md`). The texts follow the app repo's writing-style skill (`.claude/skills/writing-style/`), and the app repo is the source of truth for what the app does.

## Build and preview

Hugo extended 0.169.0, the version the workflow pins.

```bash
hugo server                 # preview at http://localhost:1313, reloads on every change
hugo --gc --minify          # build into public/ (ignored by git)
```

A build must finish without warnings.

## Publish

Every push to `main` builds and publishes the site through GitHub Pages (`.github/workflows/pages.yml`). The custom domain is set in the repository's Pages settings, and Cloudflare's DNS has `stundenplan` as a CNAME to `maxfettinger.github.io`, DNS only. GitHub Pages serves `404.html` from the root for every missing address, so `layouts/404.html` holds both languages.

## Parameters

The `params` in `hugo.toml`:

| Param | What |
|---|---|
| `owner`, `town`, `email` | the operator, as the privacy policy, the imprint and Support name them; `town` has an English value under `languages.en.params` |
| `appStoreURL` | the app's App Store address, `https://apps.apple.com/app/id<number>` without a country path; live since 6 December 2026 as `id6843635218` |

When `appStoreURL` is set:

- the start page links to it. If Apple's badge artwork lies in `static/badges/app-store-de.svg` and `static/badges/app-store-en.svg`, the link shows the badge for the page's language; otherwise it is a plain button. Download the badges from Apple's marketing resources for App Store apps and use them unchanged, as Apple's guidelines require.
- every page carries the Smart App Banner, `<meta name="apple-itunes-app" content="app-id=<number>">`, with the number taken from the address.

While it is empty, the start page says the app is coming soon instead.

Every page sets `description` in its front matter. The head builds the meta description, Open Graph tags, the canonical link and the `hreflang` links from it, with the German page as `x-default`. `robots.txt` comes from `layouts/robots.txt` and names the sitemap.

## Link previews

Every page offers `static/og-image.jpg` as its link preview, with the large card (`layouts/partials/og-image.html`). It is the App Store's product page header (`docs/release/header.png` in the app repo) cropped in the middle to 1200 x 630 and saved as a JPEG of about 80 KB, since WhatsApp leaves out large images. Make it again when the header changes:

```bash
uv run --no-project --with pillow python -c "
from PIL import Image
src = Image.open('../stundenplan/docs/release/header.png').convert('RGB')
w, h = src.size; cw = round(h * 1200 / 630); left = (w - cw) // 2
src.crop((left, 0, left + cw, h)).resize((1200, 630), Image.LANCZOS).save(
    'static/og-image.jpg', quality=85, optimize=True, progressive=True)"
```

A link to the App Store itself always previews as Apple's icon card. To share the app with the banner, share `https://stundenplan.maxfettinger.com/app/` (or `/en/app/`): a page of its own (`layouts/_default/redirect.html`, `content/app.*.md`) that carries the preview tags and forwards to `appStoreURL` with a script, since GitHub Pages can't redirect over HTTP and preview fetchers don't run scripts. It is left out of the sitemap and marked `noindex`.

## Fonts and icons

The fonts in `static/fonts/` are the app's, under the SIL Open Font License (the licences lie beside them). The `.woff2` files are the `.ttf` files repackaged without any other change, and the stylesheet names the `.ttf` as a fallback. Make them again when a font changes:

```bash
cd static/fonts
uv run --no-project --with fonttools --with brotli python -c "
from fontTools.ttLib import TTFont
for n in ['IBMPlexSans-Variable', 'PlaywriteAT-Variable']:
    f = TTFont(n + '.ttf'); f.flavor = 'woff2'; f.save(n + '.woff2')"
```

The favicons (`static/favicon-32.png`, `favicon-192.png`, `apple-touch-icon.png`) are the app's light icon, exported from the app's Icon Composer document (`app/ios/Runner/AppIcon.icon`) with Icon Composer's `ictool` (`--export-image --platform iOS --rendition Default --width 1024 --height 1024 --scale 1`) and scaled down. The touch icon lies on the paper colour `#fafaf9`, since iOS shows transparency as black. `static/favicon.ico` holds the 32 px icon at 16 and 32 px for browsers that ask for `/favicon.ico`:

```bash
cd static
uv run --no-project --with pillow python -c "
from PIL import Image
Image.open('favicon-32.png').convert('RGBA').save('favicon.ico', sizes=[(32, 32), (16, 16)])"
```

Export them again when the app icon changes.
