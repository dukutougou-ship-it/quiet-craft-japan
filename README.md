# Quiet Craft Japan

English-language static site introducing Japanese traditional crafts and
handmade everyday goods to readers overseas: maker stories, care guides and
worldwide-shipping shop introductions.

Plain HTML/CSS, no build step. Publish with GitHub Pages (main branch, root).

Cache busting: every page loads `style.css?v=13`. When `style.css` changes,
bump the version number in all HTML pages (e.g. `?v=14`) so browsers fetch
the new stylesheet instead of a cached copy.

Pages: index, about, privacy, and eleven guides (Higo zogan, wagasa,
tableware, kitchen knives, everyday crafts, ceramics care, buying from
Central Europe, gifts that ship worldwide, which craft to buy first,
how to tell real Higo zogan, and whether a paper umbrella can be used
in the rain).

## Image credits

- `hero.svg` — Kyoto room and garden photograph supplied by the site owner.
- `craft-ceramics.svg` — "Three Vases on a Wooden Table" by Noemí Jiménez,
  Pexels photo 20891778, Pexels License (free for commercial use,
  attribution not required): https://www.pexels.com/photo/three-vases-on-a-wooden-table-20891778/
- `craft-pottery-shelf.svg` — pottery on a shelf by C H E L S E A,
  Pexels photo 38303592, Pexels License:
  https://www.pexels.com/photo/38303592/
- `craft-shibori.svg` — "Ethnic artisan preparing fabric for shibori on
  floor" by Teona Swift, Pexels photo 6850651, Pexels License:
  https://www.pexels.com/photo/ethnic-artisan-preparing-fabric-for-shibori-on-floor-6850651/

Guide-list thumbnails (all Pexels License, free for commercial use,
attribution not required; resized/cropped and embedded in SVG wrappers
the same way):

- `guide-higo.svg` — "Traditional Samurai Sword Ceremony in Osaka" by
  Noe Garde, Pexels photo 31442831:
  https://www.pexels.com/photo/traditional-samurai-sword-ceremony-in-osaka-31442831/
- `guide-wagasa.svg` — "Oiled paper Japanese umbrella" by Ryutaro Tsukata,
  Pexels photo 6249519:
  https://www.pexels.com/photo/oiled-paper-japanese-umbrella-6249519/
  (guide-list thumbnail for the wagasa-in-rain question page)
- `guide-wagasa-underside.svg` — red and white janomegasa seen from
  underneath, showing the bamboo ribs; photograph provided by the editor
  (site owner) on 2026-12-20. Used in the wagasa article and the
  guide-list thumbnail.
- `guide-knives.svg` — "Top View of a Sharp Knife with a Pattern on the
  Blade" by Sternsteiger Stahlwaren, Pexels photo 16456676:
  https://www.pexels.com/photo/top-view-of-a-sharp-knife-with-a-pattern-on-the-blade-16456676/
- `guide-shipping.svg` — "Close-up of Person Packing an Order into a
  Cardboard Box" by Kampus Production, Pexels photo 7857523:
  https://www.pexels.com/photo/close-up-of-person-packing-an-order-into-a-cardboard-box-7857523/
- `guide-first-craft.svg` — "Selective Focus Photo Of Origami" (black
  origami crane) by Miguel Á. Padriñán, Pexels photo 1272837:
  https://www.pexels.com/photo/selective-focus-photo-of-origami-1272837/
- `guide-real-higo.svg` — "Close-up of hand hammering metal in
  workshop" by Sergei Starostin, Pexels photo 29226695:
  https://www.pexels.com/photo/close-up-of-hand-hammering-metal-in-workshop-29226695/
- `guide-gifts.svg` — "Brown Gift Boxes with Red Ribbon", Pexels photo
  6332412: https://www.pexels.com/photo/brown-gift-boxes-with-red-ribbon-6332412/

The tableware, everyday-crafts and ceramics-care guide thumbnails reuse
`craft-ceramics.svg`, `craft-shibori.svg` and `craft-pottery-shelf.svg`
above.

Each of the eleven guide articles also shows a large photo near the top
(some a second one in the body), reusing the same images above (the wagasa
article uses the editor-provided underside photo), with a caption and
photo credit on the page.

Craft photos were resized/recompressed and embedded in SVG wrappers
because the GitHub connector only pushes UTF-8 text files.

## Being citable by AI answers

Each guide opens with a visible "In short" answer, ends with a plain FAQ, and carries Article + FAQPage JSON-LD matching the visible text. `llms.txt` summarises the site and guides for AI systems, and `robots.txt` explicitly allows major AI crawlers. Keep the visible text and structured data in sync when editing a guide.
