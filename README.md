# bip360.org

Static website for [BIP 360: Pay-to-Merkle-Root (P2MR)](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki), served by GitHub Pages from this repository (see `CNAME`).

Plain HTML and one hand-written stylesheet. No JavaScript, no build step, no external requests: no CDN, no web fonts, no remote images.

| File | Content |
|---|---|
| `index.html` | Overview |
| `how-it-works.html` | How P2MR works, with the tree explorer and the animations |
| `bip360.html` | The text of BIP 360 |
| `faq.html` | Questions and answers, each tied to the BIP |
| `status.html` | Status in the BIP process, changelog, related proposals |
| `implementations.html` | Reference code, test vectors, implementations |
| `contribute.html` | Ways to get involved |
| `media.html` | Key facts, press kit and media coverage |
| `404.html` | Page shown by GitHub Pages for unknown paths (uses root-relative links) |
| `assets/site.css` | The only stylesheet |
| `assets/press.pdf` | Press kit |
| `images/` | Images used by the pages |
| `og/` | Link preview images |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Icons (the ICO and PNG are drawn from the SVG) |
| `robots.txt`, `sitemap.xml` | For search engines |
| `.nojekyll` | Serve the files as they are, without Jekyll |

## Preview

```sh
python3 -m http.server 8000
```

Then visit http://127.0.0.1:8000/.

## Rules the pages follow

- Every page has the same header and footer. When you change one, change it in every page.
- Each page sets a Content Security Policy in a `<meta>` tag: `default-src 'none'; style-src 'self'; img-src 'self'; base-uri 'none'; form-action 'none'`. Inline `style` attributes, `<style>` elements and executable `<script>` elements are blocked by it, so all styling lives in `assets/site.css`. The `<script type="application/ld+json">` blocks in the `<head>` are structured data for search engines: browsers never run them, so the policy does not apply to them. On `faq.html` that block repeats the questions and answers of the page; keep the two in step.
- Animations respect `prefers-reduced-motion`, and the looping ones have a "Pause animation" control.
- Scroll entrance effects only move blocks; they never change opacity, so text and focus rings keep their contrast at every scroll position.
- The dark theme is the default. The light theme follows `prefers-color-scheme: light`.

## Colors and contrast (WCAG AA)

Lowest contrast measured where each color is used, pixel by pixel in rendered pages (every page, both themes, widths 375 to 1920), including translucent layers such as tints and the hero glow. Non-text colors are computed against every background they sit on:

| Token | Dark | Light | Lowest measured (dark / light) |
|---|---|---|---|
| `--text` | `#F2F1EC` | `#14161A` | 13.11:1 / 14.51:1 |
| `--muted` | `#A3A9B3` | `#4A505C` | 6.02:1 / 4.98:1 |
| `--subtle` | `#7D8592` | `#5B6270` | 4.69:1 / 5.48:1 |
| `--accent` (text) | `#F7931A` | `#9A4A06` | 6.51:1 / 5.18:1 |
| `--accent-display` (large text only, 3:1) | `#F7931A` | `#C65F00` | as `--accent` / 4.04:1 |
| Button text on `#F7931A` | `#14100A` | `#14100A` | 8.25:1 |
| Chosen leaf ring (non-text) | `--text` | `--text` | 16.84:1 / 16.18:1 |
| `--path`, lit path in diagrams (non-text) | `#F7931A` | `#B45309` | 7.60:1 / 4.41:1 |
| `--svg-line`, unlit edges and node outlines (non-text) | `#666D79` | `#8A877E` | 3.02:1 / 3.16:1 |

`--subtle` is not used over the hero glow: text there uses `--muted`. `--accent-display` is only for headings of 24px or more.

Never put white text on `#F7931A` (2.30:1), or `#F7931A` text on a light background.

## Updating the BIP page

`bip360.html` follows `bip-0360.mediawiki` in the master branch of [bitcoin/bips](https://github.com/bitcoin/bips). The BIP text lives inside `<article class="bip">`. When the BIP changes:

1. Edit the text inside `<article>` to match the BIP. Headings keep their `id` attributes, which the other pages link to.
2. Update the table of contents if a heading was added or renamed.
3. Update the commit in the "Rendered from" line, the version in the page header, and the commit and version in the footer of every page.
   Re-check the note under "Rendered from" (the list of differences from the source), and the commit, version and dates in the section kickers (the small mono text next to each section label).
4. Check the facts on the other pages (status, sizes, FAQ) against the new version.

## Search engines

- When a page changes, update its `<lastmod>` in `sitemap.xml` and its "Page updated" date; leave the other pages' dates alone.

## Link preview image

The pages point `og:image` and `twitter:image` to `https://bip360.org/og/bip360-card-v1.png`. Some sites keep their own copy of a preview image, so to change the card, add it under a new name (for example `bip360-card-v2.png`) and update the tags in every page instead of replacing the file.
