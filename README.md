# koda-b11-html1

HTML practice project about hyperlinks. The home page is `index.html`, an article about M83's track "Outro". Four words in the article link to dictionary pages in the `dictionary` folder, and each dictionary page links back to the home page.

## Pages

### index.html

The article. The words "triumph", "haunting", "prominently", and "staccato" link to dictionary pages. The External Links section lists Spotify, YouTube, and Wikipedia.

![index.html](index.png)

### dictionary/triumph.html

Dictionary entry for "triumph".

![triumph.html](triumph.png)

### dictionary/haunting.html

Dictionary entry for "haunting".

![haunting.html](haunting.png)

### dictionary/staccato.html

Dictionary entry for "staccato".

![staccato.html](stacacato.png)

### dictionary/prominently.html

Dictionary entry for "prominently".

![prominently.html](prominently.png)

## Hyperlinks

Every link is an `<a>` tag. The `href` attribute sets the destination. The `target` attribute sets which tab opens it. A link without `target` opens in the same tab.

| Page              | Link text         | href                                                                | target   | Behavior |
| :---------------- | :---------------- | :------------------------------------------------------------------ | :------- | :------- |
| index.html        | triumph           | `./dictionary/triumph.html`                                         | none     | same tab |
| index.html        | haunting          | `./dictionary/haunting.html`                                        | none     | same tab |
| index.html        | prominently       | `./dictionary/./prominently.html`                                   | none     | same tab |
| index.html        | staccato          | `./dictionary/staccato.html`                                        | none     | same tab |
| index.html        | Spotify           | `https://open.spotify.com/track/2QVmiA93GVhWNTWQctyY1K`             | `_blank` | new tab  |
| index.html        | Youtube           | `https://youtu.be/1cEy4UyYHI0?si=ua3GzHI9MxkwTpL9`                  | `_blank` | new tab  |
| index.html        | M83 on Wikipedia  | `https://en.wikipedia.org/wiki/M83_(band)`                          | `_blank` | new tab  |
| dictionary/*.html | Back to Home Page | `../index.html`                                                     | none     | same tab |
| dictionary/*.html | the entry word    | `https://www.oxfordlearnersdictionaries.com/definition/english/...` | `_blank` | new tab  |

The project uses three kinds of links:

1. Internal links. Words in the article point to pages in the `dictionary` folder with relative paths like `./dictionary/triumph.html`. They have no `target` attribute, so the browser replaces the article with the dictionary page.
2. Back links. Every dictionary page has a "Back to Home Page" link with `href="../index.html"`. The `../` moves up one folder, out of `dictionary`. It also opens in the same tab.
3. External links. The Spotify, YouTube, and Wikipedia links on `index.html`, and the Oxford Advanced Learner's Dictionary links on the dictionary pages, all use `target="_blank"`. Each one opens in a new tab, so the project page stays open.
