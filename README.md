# koda-b11-html1

HTML practice project about attributes. The home page is `index.html`, an article about M83's track "Outro". Four words in the article link to dictionary pages in the `dictionary` folder, and each dictionary page links back to the home page.

An attribute is written inside the opening tag as `name="value"`. It changes how a tag behaves or looks without changing the content.

## Pages

### index.html

![index.html](index.png)

## Attributes on index.html

| Tag         | Attribute                                                                | Effect                                                                                        |
| :---------- | :----------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- |
| `<html>`    | `lang="en"`                                                              | Sets the page language. Screen readers pick the English voice.                                |
| `<meta>`    | `charset="UTF-8"`                                                        | Sets the character encoding, so characters like `&mdash;` and curly quotes display correctly. |
| `<meta>`    | `name="viewport"` with `content="width=device-width, initial-scale=1.0"` | Makes the page width follow the device screen width.                                          |
| `<body>`    | `text="white"`                                                           | Sets the default text color for the whole page.                                               |
| `<body>`    | `bgcolor="black"`                                                        | Sets the page background color.                                                               |
| `<section>` | `align="center"`                                                         | Centers the title, image, and quote inside the section.                                       |
| `<h1>`      | `contenteditable="true"`                                                 | Lets the visitor edit the title text directly in the browser.                                 |
| `<img>`     | `src="album-cover.jpeg"`                                                 | Sets which image file to display.                                                             |
| `<img>`     | `alt="Hurry Up, We're Dreaming album cover"`                             | Shows this text if the image fails to load. Screen readers read it aloud.                     |
| `<img>`     | `width="400"`                                                            | Sets the image width in pixels. The height scales to keep the ratio.                          |
| `<p>`       | `dir="rtl"`                                                              | Sets the paragraph direction to right to left. The text aligns to the right edge.             |
| `<p>`       | `align="center"`                                                         | Centers the paragraph text.                                                                   |
| `<abbr>`    | `title="Compact Disc"`                                                   | Shows a tooltip with the full form of "CD" on hover.                                          |
| `<pre>`     | `width="20"`                                                             | Sets the maximum character width of the preformatted block.                                   |
| `<code>`    | `lang="javascript"`                                                      | Marks the code block as JavaScript, so browsers and tools can treat it as code.               |
| `<ul>`      | `type="square"`                                                          | Changes the list bullets from discs to squares.                                               |
| `<a>`       | `href="..."`                                                             | Sets the link destination.                                                                    |
| `<a>`       | `target="_blank"`                                                        | Opens the link in a new tab.                                                                  |
| `<iframe>`  | `src="https://www.youtube.com/embed/1cEy4UyYHI0"`                        | Sets which page loads inside the frame.                                                       |
| `<iframe>`  | `width="560"` and `height="315"`                                         | Sets the frame size in pixels.                                                                |
| `<iframe>`  | `title="M83 Outro"`                                                      | Describes the frame content for screen readers.                                               |
| `<iframe>`  | `allowfullscreen`                                                        | Enables the fullscreen button on the YouTube player.                                          |

### dictionary/triumph.html

![triumph.html](triumph.png)

### dictionary/haunting.html

![haunting.html](haunting.png)

### dictionary/staccato.html

![staccato.html](staccato.png)

### dictionary/prominently.html

![prominently.html](prominently.png)

## Attributes on the dictionary pages

| Tag      | Attribute                                                                | Effect                                                                                                                                              |
| :------- | :----------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<html>` | `lang="en"`                                                              | Sets the page language.                                                                                                                             |
| `<meta>` | `charset="UTF-8"`                                                        | Sets the character encoding.                                                                                                                        |
| `<meta>` | `name="viewport"` with `content="width=device-width, initial-scale=1.0"` | Makes the page width follow the device screen width.                                                                                                |
| `<a>`    | `href="../index.html"`                                                   | Sets the destination of the "Back to Home Page" link.                                                                                               |
| `<a>`    | `href="https://www.oxfordlearnersdictionaries.com/..."`                  | Sets the destination of the dictionary link.                                                                                                        |
| `<a>`    | `target="_blank"`                                                        | Opens the dictionary site in a new tab.                                                                                                             |
| `<li>`   | `type="A"`, `type="1"`, or `type="i"`                                    | Changes the numbering of one list item. `A` gives uppercase letters, `1` gives numbers, `i` gives lowercase roman numerals. Used in `triumph.html`. |

## Deprecated attributes

`text`, `bgcolor`, `align`, and the `type` attribute on `<ul>` and `<li>` are deprecated in HTML5. Browsers still support them, but CSS is the current way to do the same thing. `align="center"` becomes `style="text-align: center"`, `bgcolor="black"` becomes `style="background-color: black"`, and `type="square"` becomes `style="list-style-type: square"`.
