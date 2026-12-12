# gamal-links

One link for every profile and project. Bilingual (Arabic / English) single-page links site, mobile first.

- Live: https://gamal-links.vercel.app
- Plain static HTML, CSS and vanilla JS in one file. No build step, no dependencies.
- Arabic is the default language and the page is RTL; the toggle switches to English (LTR). The choice is remembered, and `?lang=en` opens straight in English.

## Editing

Everything lives in `index.html`. To change a link, edit the `href` on its `.card` anchor. Each text node carries `data-en` and `data-ar` attributes; the language switcher swaps them.

## Deploy

Static: upload the folder to Vercel (or connect this repo to a Vercel project).
