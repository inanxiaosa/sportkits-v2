# All-kits — second implementation (three shirts, measured)

Course: **Introduction to Digital Services — DIG001IT1AE-3033 (Chengdu)**
Built from the **Web site plan in `3.pdf`** (All-kits · football jersey store · 3 pages), as a
**separate build** from my graded “My GitHub website” project: different palette, different type,
different products, different copy, different artwork. Nothing is reused from that site.

> 3 pages · mobile first · **HTML + CSS only, no JavaScript** · 0 errors in the W3C validator · 62 kB

---

## The three pages (as in the plan's sitemap)

| File | Job | In-page anchors |
|---|---|---|
| `index.html` | Promotion: the promise, three shirts, the heuristic review, the shop story | `#question` |
| `size.html` | Size and fit: six size buttons, stock line, chart in centimetres, fit note, cart line | `#chart` |
| `payment.html` | Payment: summary, edit link, delivery, three methods, card fields, total on the button | `#summary`, `#help`, `#done` |

Header on all three pages: **Home · Size and fit · Payment**, current page underlined; on a phone the
same links open from a ☰ panel.

## The five questions the site answers (plan → implementation)

The plan was written after a heuristic review of an old shop. The home page carries that review as a
table, so the design decisions are visible instead of implied:

| Where a customer stopped | Old shop | This site | Page |
|---|---|---|---|
| “Is my size there?” | stock hidden until the cart | the stock line changes with the size pressed | `size.html` |
| “Will it fit?” | no measurements | chest, length and sleeve in centimetres | `size.html#chart` |
| “What will I pay?” | delivery added last | total printed on the button, before any field | `payment.html` |
| “Wrong size” | no way back | “Edit the order” above the summary | `payment.html#summary` |
| “Card declined” | blank page | recovery block, order held 48 hours | `payment.html#help` |

## What is different from my other builds

| | this build | my graded site |
|---|---|---|
| Palette | charcoal `#12100E`, bone `#F5F1E8`, clay `#B4552D`, olive `#6E7A47` | green / navy systems |
| Type | Space Grotesk (headings) + Inter (text) + Consolas for labels | other pairs |
| Artwork | three duotone shirt drawings, a rail scene, a measuring diagram, a delivery timeline (all SVG, 10 kB) | different illustrations |
| Products | Away 1994 €129 · Third 2002 €139 · Home 1988 €149 | — |
| Structure | heuristic-review table on the home page, timeline on the payment page | — |
| Word choice | one word for the product everywhere: **shirt** | — |

## How the interactive parts work without JavaScript

| Behaviour | Mechanism |
|---|---|
| ☰ menu under 680 px | `<input type="checkbox">` + `<label>`, CSS `:checked ~ .nav` |
| Stock line follows the chosen size | six radios + `.picker:has(#s-xl:checked) .stock-xl` |
| Card fields only for card | `.paybox:has(#m-card:checked) .cardbox` |
| Total and the pay button follow delivery | `.paybox:has(#d-std:checked) .total-std` and the two label spans |
| Smooth jump to `#chart`, `#help` | `scroll-behavior: smooth` + `scroll-padding-top` |
| Buttons press down 1 px | `transform` on `:active`, 120 ms |

## Accessibility

Skip link, 2 px clay focus ring, 46 px size buttons and 48 px option rows, `th scope` in both tables,
visible labels on every field, status never carried by colour alone (the words “In stock” / “Sold out”
are printed next to the square), `prefers-reduced-motion`, and a print stylesheet.

## Files

```
index.html   size.html   payment.html
css/style.css
images/  shirt-away-1994.svg  shirt-third-2002.svg  shirt-home-1988.svg
         hero-rail.svg  fit-diagram.svg  delivery-timeline.svg
README.md
```

Total 62 kB — the six drawings are 10 kB of it; there are no photos and no fonts in the repository
(Inter and Space Grotesk load from Google Fonts with local fallbacks).

## Run it locally

```bash
python -m http.server 8000
# then open http://127.0.0.1:8000
```

## Publish on GitHub Pages

1. New **public** repository, e.g. `all-kits`.
2. **uploading an existing file** → drag in `index.html`, `size.html`, `payment.html`, `README.md`,
   `css/`, `images/`.
3. Commit.
4. **Settings → Pages → Deploy from a branch → main / (root) → Save.**
5. `https://<username>.github.io/all-kits/`

## Checks that were run

| Check | Result |
|---|---|
| W3C Nu HTML checker, 3 pages | 0 errors, 0 warnings |
| Internal links and anchors | 46 checked, 0 broken |
| `<script>` tags | 0 |
| Size buttons → stock line | M shown by default, XL switches the line |
| Delivery → total and button label | €153.90 → €148.00 verified |
| Method → card fields | hidden for MobilePay, back for card |
