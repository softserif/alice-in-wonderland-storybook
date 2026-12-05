# Alice's Adventures in Wonderland (storybook)

An interactive picture book in the style of an old hand-inked storybook: cream paper, brown-black ink, Art Nouveau frames. Each of the twelve chapters of Lewis Carroll's book is one full-screen illustration in which exactly one thing is painted red. Click the red thing to move on to the next chapter; nothing else is clickable, and free scrolling is turned off.

- A title page explains how to read the book, followed by a framed contents page. Chapters you have already read show in colour and can be opened from there.
- Each chapter shows its number and name at the top left and a few lines from the book at the bottom, like subtitles.
- After chapter XII comes a closing page, "Wake up, Alice dear!". A HOME link on every page returns to the title.

By Christina Wang, 2026. The text excerpts are from Lewis Carroll's *Alice's Adventures in Wonderland* (1865, public domain).

## Run it

Open `index.html` in a browser. No build step or server needed. (Opened straight from disk, some browsers block reading the click masks, so the whole picture becomes clickable; serve the folder, for example with `python3 -m http.server`, to keep clicks to the red area only.)

## Files

- `index.html` – the whole site (HTML, CSS and JavaScript)
- `img/chN.webp` – the chapter pictures, kept whole
- `img/chN-hit.png` – a small hidden mask of each picture's red area; only clicks inside it turn the page
- `img/chN-thumb.webp` – the round pictures on the contents page
- `img/cover.webp`, `img/contents.webp`, `img/end.webp` – title, contents and closing pages
