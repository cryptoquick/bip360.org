# bip360.org

Static website for [BIP 360: Pay-to-Merkle-Root (P2MR)](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki), served by GitHub Pages from this repository (see `CNAME`).

| File | Content |
|---|---|
| `index.html` | Home page |
| `bip360.html` | The text of BIP 360 |
| `media.html` | Media coverage |
| `images/` | Images used by the pages |
| `og/` | Link preview images |
| `assets/` | Press kit |

## Preview

```sh
python3 -m http.server 8000
```

Then visit http://127.0.0.1:8000/.

## Updating the BIP page

`bip360.html` follows `bip-0360.mediawiki` in the master branch of [bitcoin/bips](https://github.com/bitcoin/bips). When the BIP changes there, edit `bip360.html` by hand to match it and update the date after "Updated" at the end of the page.

## Link preview image

The pages point `og:image` and `twitter:image` to `https://bip360.org/og/bip360-card-v1.png`. Some sites keep their own copy of a preview image, so to change the card, add it under a new name (for example `bip360-card-v2.png`) and update the tags in the three pages instead of replacing the file.
