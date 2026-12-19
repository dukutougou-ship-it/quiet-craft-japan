# Quiet Craft Japan

English-language static site introducing Japanese traditional crafts and
handmade everyday goods to readers overseas: maker stories, care guides and
worldwide-shipping shop introductions.

Plain HTML/CSS, no build step. Publish with GitHub Pages (main branch, root).

Cache busting: every page loads `style.css?v=5`. When `style.css` changes,
bump the version number in all HTML pages (e.g. `?v=6`) so browsers fetch
the new stylesheet instead of a cached copy.

Pages: index, about, and five guides (tableware, kitchen knives, everyday
crafts, ceramics care, gifts that ship worldwide).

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

Craft photos were resized/recompressed and embedded in SVG wrappers
because the GitHub connector only pushes UTF-8 text files.
