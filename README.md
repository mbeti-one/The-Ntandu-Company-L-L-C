# The Ntandu Company LLC — website

Static one-page storefront, served by GitHub Pages at
<https://www.the-ntandu-company.com/>.

There is no build step. Everything is plain HTML, CSS and JavaScript.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The storefront (all products, styles and payment wiring) |
| `Media.htm` | Content library page (not linked from the store) |
| `welcome-banner.jpg` | Social-preview image (`og:image`); not shown on the page |
| `logo.jpg` | Company logo, overlaid on the banner |
| `butane-stove.jpg` | Butane stove product photo |
| `butane-cartridges.jpg` | Butane cartridge product photo |
| `ebay-store-banner.jpg` | Unused; kept for the eBay listing |
| `favicon.svg` | Browser tab icon |
| `CNAME` | Custom domain for GitHub Pages |

## Local preview

```powershell
python -m http.server 8080
```

Then open <http://localhost:8080/>. Opening `index.html` directly also works,
except that the PayPal button may not render from a `file://` URL.

## Deploy

Push to `main`. GitHub Pages publishes the repository root automatically.

## Known issues to fix

### Payment links (important)

Each product needs its **own** checkout, otherwise customers are charged the
wrong amount.

- **Coinbase:** 13 "Buy with Coinbase" buttons use only 5 checkout links. The
  five products sharing `61f09915-…` and the five sharing `a49edc74-…` are
  marked with `TODO(payment)` in `index.html`. Create one checkout per product
  and replace each `href`.
- **PayPal:** every product renders the same hosted button
  (`ZBQ8323ECLZJ6`) from the `PAYPAL_BUTTONS` map at the bottom of
  `index.html`. Create a hosted button per price and change the map values.

### Other

- `Media.htm` links are placeholders until the real Drive folders exist.
- Decide on one canonical host (`www` vs apex) and redirect the other; both
  currently serve the same page.
