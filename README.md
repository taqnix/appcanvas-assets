# appcanvas-assets

Pictures for the CodeCanyon description of **AppCanvas for WooCommerce**. Envato's description editor takes images only by URL, so these files must be online
(on this host) for as long as the item is on sale.

This is the exact folder tree to put on a static host. Upload the CONTENT of this folder (not the folder itself) so that the pictures end up at
`https://<host>/<path>/desc/01-home.jpg`:

```
desc/            the pictures (all JPEG, lowercase names, no spaces)
index.html       a test page: open it on the host, all pictures must load, it prints every final URL
.nojekyll        tells GitHub Pages to serve the files as they are (harmless elsewhere)
README.md        this file
```

## Rules

* **Never rename or move a file.** The description points at these names. To change a picture, replace the file with the SAME name.
* HTTPS only.
* Keep the host and the files online for as long as the item is on sale.
* The six pictures whose names start with a number (`01-home`, `01-designer-home-coffee-tea`, `02-designer-templates-gallery`, `03-after`, `01-home-ar`, `05-cart`) are the ones
  that `marketing/listing/codecanyon/make_description.py` puts into the description; the rest are extra pictures you may add yourself.
* The thirteen pictures `g-01-hero` to `g-13-app-screens` are the "Google-looking" set (bright, rounded cards, Google Sans; style only, no Google logos) for the feature-showcase description.
  They are made by `marketing/images/_src/gen.mjs` + `render.mjs` (pages `g-*`) and copied here by `hosting.mjs`; the master copies are in `marketing/images/codecanyon/desc-google/`.

## Files

| File | Pixels | Bytes | What it is |
|---|---|---|---|
| `desc/01-home.jpg` | 1200x800 | 92,891 | slot app/coffee-tea/01-home.png (Coffee & tea home on an iPhone simulator) |
| `desc/01-designer-home-coffee-tea.jpg` | 1200x800 | 134,038 | slot designer/01-designer-home-coffee-tea.png (the designer) |
| `desc/02-designer-templates-gallery.jpg` | 1200x800 | 185,967 | slot designer/02-designer-templates-gallery.png (Templates panel) |
| `desc/03-after.jpg` | 1200x800 | 104,561 | slot app/live-update/03-after.png (the app after a published change) |
| `desc/01-home-ar.jpg` | 1200x800 | 91,827 | slot app/modest-fashion/01-home-ar.png (Arabic, right to left) |
| `desc/05-cart.jpg` | 1200x800 | 85,218 | slot app/coffee-tea/05-cart.png (the cart) |
| `desc/24-ready-made-apps.jpg` | 1200x675 | 297,856 | extra: the 24 app templates as a grid |
| `desc/right-to-left-pair.jpg` | 1200x675 | 98,454 | extra: English and Arabic pair |
| `desc/industry-apps-strip.jpg` | 1200x675 | 157,079 | extra: three industry apps |
| `desc/three-apps-light-dark-arabic.jpg` | 1280x720 | 130,852 | extra: three phones (light, dark, Arabic), = Preview3 |
| `desc/live-update-before-after.jpg` | 1280x720 | 108,589 | extra: live update before / after, = Preview6 |
| `desc/demo-content-22-shop-types.jpg` | 1280x720 | 142,721 | extra: Demo content screen, = Preview13 |
| `desc/product-and-cart-screens.jpg` | 1280x720 | 128,071 | extra: product pages and cart in the app, = Preview15 |
| `desc/build-app-service-notice.jpg` | 1280x720 | 118,383 | extra: Build app, the notice about the outside service and the consent (before) and the applications (after), = Preview16 |
| `desc/g-01-hero.jpg` | 1200x630 | 105,416 | Google-style set: hero (3 phones, headline "Your WooCommerce store, as a real mobile app") |
| `desc/g-02-designer.jpg` | 1200x750 | 100,199 | Google-style set: designer in a browser card with 4 chips |
| `desc/g-03-apps.jpg` | 1200x750 | 238,509 | Google-style set: 24 ready-made apps grid |
| `desc/g-04-publish.jpg` | 1200x750 | 106,844 | Google-style set: publish once, before / after phones |
| `desc/g-05-languages.jpg` | 1200x750 | 117,095 | Google-style set: English, Arabic and 40 languages (3 phones) |
| `desc/g-06-features.jpg` | 1200x1000 | 102,853 | Google-style set: "Everything a store app needs", 12 feature tiles |
| `desc/g-07-steps.jpg` | 1200x520 | 61,053 | Google-style set: from install to your app in 3 steps |
| `desc/g-08-download.jpg` | 1200x640 | 77,497 | Google-style set: what you get in the download (4 cards) |
| `desc/g-09-demo.jpg` | 1200x750 | 172,630 | Google-style set: demo content for 22 shop types (6 industry apps) |
| `desc/g-10-designer-features.jpg` | 1200x900 | 127,879 | Google-style set: designer tools, 12 feature tiles |
| `desc/g-11-app-features.jpg` | 1200x900 | 121,212 | Google-style set: what customers get in the app, 12 feature tiles |
| `desc/g-12-try-demo.jpg` | 1200x750 | 114,280 | Google-style set: try the live demo (3 steps, demo login page and designer screenshots) |
| `desc/g-13-app-screens.jpg` | 1200x1056 | 290,884 | Google-style set: ten real app screens (the Flutter screenshot set) in two rows |

Made from the real screenshots of the product (nothing retouched). Sources and how they were made: `marketing/images/README.md`. Full steps for hosting:
`marketing/listing/codecanyon/IMAGE-HOSTING.md`.
