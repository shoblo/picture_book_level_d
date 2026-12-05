# Picture books 5th (RAZ level D)

An interactive English picture-book website for young readers: 39 level D books with new original pictures,
read-along audio and words that light up as they are read.

- Big arrows, swipe, page dots and an auto-read switch; tap a picture or a word to hear the sentence.
- The shelf shows two new books a day (changing at local midnight, no repeats until every book has been shown).
  Add `?all` to the address to see every book.

## Layout

- `index.html`, `books/`, `.nojekyll` — the website (each book folder has `cover.svg`, its MP3s and one `pictures.js`).
- `drawing-scripts/` — the Python scripts that draw the pictures (`make5_*.py`, helpers in `b5lib.py`) and build
  the site (`site-tools/`: `audio5.py`, `books5.py`, `build_index5.py`, `index5.template.html`, `test5.py`).

## Publish with GitHub Pages

Settings → Pages → Source: deploy from a branch → `main`, folder `/ (root)`.
