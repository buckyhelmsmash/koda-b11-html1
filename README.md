# koda-b11-html1 (Tag and Attribute Modern Replacement)

HTML practice project about styling (internal, external, inline). The home page is `index.html`, an article about M83's track "Outro". Four words in the article link to dictionary pages in the `dictionary` folder, and each dictionary page links back to the home page.

## On this assignment, replace all inline css into external css in style/stye.css

All styling now lives in the external stylesheet `style/stye.css`, and every page links to it with `<link rel="stylesheet" href="...">`.

| Page                      | Inline CSS                            | Replaced with                    | Note                                                                                         |
| :------------------------ | :------------------------------------ | :------------------------------- | :------------------------------------------------------------------------------------------- |
| `index.html`              | `<body text="white" bgcolor="black">` | `body` rule in the stylesheet    | `text` and `bgcolor` on `<body>` are obsolete in HTML5.                                      |
| `index.html`              | `<section align="center">`            | `section` rule in the stylesheet | `align` is obsolete on all elements.                                                         |
| `index.html`              | `<p align="center">`                  | `<p class="center">`             | `align` is obsolete on all elements.                                                         |
| `index.html`              | `<small>` around "Cloud Atlas"        | `<span class="small">`           | Replaced with a neutral `<span>` styled through CSS.                                         |
| `index.html`              | `<pre width="20">`                    | `<pre class="code-block">`       | `width` on `<pre>` is obsolete. The class sets `width: 20ch`.                                |
| `index.html`              | `<ul type="square">`                  | `<ul class="music-list">`        | `type` on `<ul>` is obsolete. The External Links list now uses a custom emoji counter style. |
| `dictionary/triumph.html` | `<li type="A">`                       | `<li class="hiragana-item">`     | `type` on `<li>` is obsolete. The marker differs from the old uppercase letters.             |
| `dictionary/triumph.html` | `<li type="1">`                       | `<li class="disclosure-item">`   | `type` on `<li>` is obsolete. The marker differs from the old numbers.                       |
| `dictionary/triumph.html` | `<li type="i">`                       | `<li class="roman-item">`        | `type` on `<li>` is obsolete. Same lowercase roman numeral marker.                           |

## Pages

Every page below is styled by the external stylesheet. The snapshots in `snapshot/` are the evidence of the change after the inline CSS was extracted.

### index.html

![index.html](snapshot/index.png)

On index.html there's no new UI update or changes, after updating the obsolete HTML tags and attributes. The inline styles were moved into the stylesheet, so the markup only carries `class` attributes. The black background and centered header now come from the `body` and `section` rules. The one visible difference is the External Links list, which now uses the `music` emoji counter style (🎹 🥁 🎸).

### dictionary/triumph.html

![triumph.html](snapshot/triumph.png)

The three definition items keep their custom markers from the stylesheet: `hiragana` (あ), `disclosure-open` (▼), and `lower-roman` (iii.). The nested example lists use the `animal` emoji counter style from the global `ul` rule.

### dictionary/haunting.html

![haunting.html](snapshot/haunting.png)

The page now links the stylesheet, so it has the same black background as the home page. The nested example list uses the `animal` emoji counter style.

### dictionary/staccato.html

![staccato.html](snapshot/staccato.png)

The page now links the stylesheet, so it has the same black background as the home page. Both definition lists use the `animal` emoji counter style for their nested examples.

### dictionary/prominently.html

![prominently.html](snapshot/prominently.png)

The page now links the stylesheet, so it has the same black background as the home page. Both definition lists use the `animal` emoji counter style for their nested examples.

## Stylesheet

All pages are styled by `style/stye.css`. It contains the page styles, the class replacements for the obsolete attributes, and four custom emoji counter styles for lists.

| Selector           | CSS                                          | Purpose                                                          |
| :----------------- | :------------------------------------------- | :--------------------------------------------------------------- |
| `body`             | `color: whitesmoke; background-color: black` | Sets the default text color and the page background color.       |
| `section`          | `text-align: center`                         | Centers the title, image, and quote inside the section.          |
| `.small`           | `font-size: small`                           | Makes the text smaller than the surrounding text.                |
| `.center`          | `text-align: center`                         | Centers the paragraph text.                                      |
| `.code-block`      | `width: 20ch`                                | Sets the width of the preformatted block.                        |
| `.square-list`     | `list-style-type: square`                    | Changes the list bullets to squares.                             |
| `.hiragana-item`   | `list-style-type: hiragana`                  | Marks the first definition item with hiragana characters.        |
| `.disclosure-item` | `list-style-type: disclosure-open`           | Marks the second definition item with an open disclosure marker. |
| `.roman-item`      | `list-style-type: lower-roman`               | Marks the third definition item with lowercase roman numerals.   |
| `ul`               | `list-style-type: animal`                    | Sets every `<ul>` to use the `animal` emoji counter style.       |
| `.fruit-list`      | `list-style-type: fruit`                     | Uses the `fruit` emoji counter style.                            |
| `.weather-list`    | `list-style-type: weather`                   | Uses the `weather` emoji counter style.                          |
| `.music-list`      | `list-style-type: music`                     | Uses the `music` emoji counter style.                            |

### Custom emoji counter styles

An `@counter-style` rule defines a named list marker. Each style below uses `system: fixed` with a `symbols` list, so items are marked with the emoji in order.

| Name      | Emoji                                                             | Used by          |
| :-------- | :---------------------------------------------------------------- | :--------------- |
| `animal`  | 🐵 🐶 🐺 🦊 🦝 🐱 🦁 🐯 🐮 🐷 🐹 🐰 🐻 🐻‍❄️ 🐨 🐼 🐔 🦉 🐸 🐊 🐢 🪰 | all `<ul>` lists |
| `fruit`   | 🍎 🍌 🍇 🍉 🍓 🍒 🍑 🍍 🥝 🥭 🍊 🍋                               | `.fruit-list`    |
| `weather` | ☀️ 🌤️ ⛅ 🌧️ ⛈️ 🌈 ❄️ ☁️ 🌪️ 🌫️                                     | `.weather-list`  |
| `music`   | 🎹 🥁 🎸 🎺 🎻 🎷 🪗 🎤 🎧 🎶                                     | `.music-list`    |

With `system: fixed`, the marker goes blank once a list has more items than the style has symbols. The `animal` style has 22 symbols, and the other three have 10 to 12.

## Notes on CSS values

`align="center"` becomes `text-align: center`, `bgcolor="black"` becomes `background-color: black`, and `type="square"` becomes `list-style-type: square`. CSS lengths need a unit, so `width: 20` on its own is invalid; `.code-block` uses `20ch`, which is 20 characters wide.
