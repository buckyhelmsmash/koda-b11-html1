# koda-b11-html1 (Tag and Attribute Modern Replacement)

HTML practice project about attributes. The home page is `index.html`, an article about M83's track "Outro". Four words in the article link to dictionary pages in the `dictionary` folder, and each dictionary page links back to the home page.

An attribute is written inside the opening tag as `name="value"`. It changes how a tag behaves or looks without changing the content.

## On this assignment, removed several obsolete HTML tags and attributes and replaced them with the modern replacement

The obsolete attributes below were removed and replaced with inline CSS

| Page                      | Obsolete                              | Replaced with                                          | Note                                                                             |
| :------------------------ | :------------------------------------ | :----------------------------------------------------- | :------------------------------------------------------------------------------- |
| `index.html`              | `<body text="white" bgcolor="black">` | `<body style="color: white; background-color: black">` | `text` and `bgcolor` on `<body>` are obsolete in HTML5.                          |
| `index.html`              | `<section align="center">`            | `<section style="text-align: center">`                 | `align` is obsolete on all elements.                                             |
| `index.html`              | `<p align="center">`                  | `<p style="text-align: center">`                       | `align` is obsolete on all elements.                                             |
| `index.html`              | `<small>` around "Cloud Atlas"        | `<span style="font-size: small">`                      | Replaced with a neutral `<span>` styled through CSS.                             |
| `index.html`              | `<pre width="20">`                    | `<pre style="width: 20">`                              | `width` on `<pre>` is obsolete.                                                  |
| `index.html`              | `<ul type="square">`                  | `<ul style="list-style-type: square">`                 | `type` on `<ul>` is obsolete.                                                    |
| `dictionary/triumph.html` | `<li type="A">`                       | `<li style="list-style-type: hiragana">`               | `type` on `<li>` is obsolete. The marker differs from the old uppercase letters. |
| `dictionary/triumph.html` | `<li type="1">`                       | `<li style="list-style-type: disclosure-open">`        | `type` on `<li>` is obsolete. The marker differs from the old numbers.           |
| `dictionary/triumph.html` | `<li type="i">`                       | `<li style="list-style-type: lower-roman">`            | `type` on `<li>` is obsolete. Same lowercase roman numeral marker.               |

## Pages

### index.html

![index.html](index.png)

On index.html there's no new UI update or changes, after updating the obselete HTML tags and Attributs

### dictionary/triumph.html

![triumph.html](triumph.png)

I've don some changes in /dictionary/triumph.html for the list style type using inline CSS, below the latest UI changes

![new triumph.html](triumph-obselete.png)
