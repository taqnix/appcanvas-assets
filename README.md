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
| `desc/three-apps-light-dark-arabic.jpg` | 1170x780 | 157,230 | extra: three phones (light, dark, Arabic), = Preview3 |
| `desc/live-update-before-after.jpg` | 1170x780 | 132,416 | extra: live update before / after, = Preview6 |
| `desc/demo-content-22-shop-types.jpg` | 1170x780 | 183,041 | extra: Demo content screen, = Preview13 |
| `desc/product-and-cart-screens.jpg` | 1170x780 | 150,856 | extra: product pages and cart in the app, = Preview15 |

Made from the real screenshots of the product (nothing retouched). Sources and how they were made: `marketing/images/README.md`. Full steps for hosting:
`marketing/listing/codecanyon/IMAGE-HOSTING.md`.
