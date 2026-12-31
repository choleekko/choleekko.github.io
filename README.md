# Anime Collection Website

A hand-coded, pixel-art style anime collection website built with **HTML5 and CSS3** only. It started as a personal front-end practice project and has grown into a small multi-page site with a landing page, a collection wall, and eight detail pages.

## Pages

| Page | Path | Description |
| --- | --- | --- |
| Home | `index.html` | Landing page with a twinkling starfield, pixel title, cover illustration and an ENTER button |
| Collection Wall | `pages/page1.html` | 4 x 2 grid of eight anime titles; posters and names both link to detail pages |
| Band Detail Pages | `pages/detail/k-on.html`<br>`pages/detail/mygo.html`<br>`pages/detail/girls-band-cry.html`<br>`pages/detail/ave-mujica.html` | Title, embedded Bilibili music video and a back button |
| Synopsis Detail Pages | `pages/detail/darling-in-the-franxx.html`<br>`pages/detail/arcane-s1.html`<br>`pages/detail/arcane-s2.html` | Title, short English synopsis in a document-style card and a back button |
| Character Map Page | `pages/detail/makeine.html` | Group photo with six circular overlay hotspots; clicking a character's head opens her profile |
| Character Profile Pages | `pages/detail/makeine-anna.html`<br>`pages/detail/makeine-lemon.html`<br>`pages/detail/makeine-chika.html`<br>`pages/detail/makeine-koto.html`<br>`pages/detail/makeine-yumeko.html`<br>`pages/detail/makeine-kaju.html` | English character synopsis in the same document-style card, with a back button to the group photo |

### Collection list

| # | Title | Detail page | Content |
| --- | --- | --- | --- |
| 1 | K-ON! | `k-on.html` | Bilibili video (`BV1t64y1a7mm`) |
| 2 | MyGO!!!!! | `mygo.html` | Bilibili video (`BV1as4y1r7iA`) |
| 3 | Girls Band Cry | `girls-band-cry.html` | Bilibili video (`BV1ox4y1e71S`) |
| 4 | Ave Mujica | `ave-mujica.html` | Bilibili video (`BV1xYkgYJELE`) |
| 5 | DARLING in the FRANXX | `darling-in-the-franxx.html` | English synopsis |
| 6 | Makeine: Too Many Losing Heroines! | `makeine.html` | Interactive character group photo + 6 profile pages |
| 7 | Arcane (Season 1) | `arcane-s1.html` | English synopsis |
| 8 | Arcane (Season 2) | `arcane-s2.html` | English synopsis |

## Features

- **Pixel-art visual identity**: pixel fonts, hard-edged text shadows, square corner decorations and starry night gradients.
- **Pure HTML + CSS**: no JavaScript, build tools or frameworks.
- **Layered CSS architecture**: shared base styles, page-specific styles and component styles kept in separate files.
- **Design tokens**: colors are defined once in `:root` and reused through CSS variables such as `var(--yellow)` and `var(--bg-deep)`.
- **Interactive collection cards**: cards lift on hover, posters zoom in three discrete steps and names get a pixel drop shadow.
- **Clickable character map**: six percentage-positioned circular links sit over the Makeine group photo, scaling with the image and highlighting on hover; each character's head links to her profile page, with a text navigation bar as an alternative.
- **Responsive layout**: the collection grid drops from 4 columns to 2 on tablets and adapts spacing on phones.
- **Fixed starfield layer**: stars stay in place while the page scrolls without blocking mouse clicks.
- **Local assets**: fonts and posters are stored in the project, so the pages work offline. Embedded videos require an internet connection.

## Tech Stack

- HTML5 semantic markup
- CSS3: custom properties, Flexbox, Grid, positioning, gradients, pseudo-elements, transitions, keyframe animations and media queries
- Local web fonts:
  - **Press Start 2P** for headings and UI labels
  - **Pixelify Sans** for English synopsis body text
- Bilibili player embedded with `<iframe>` (no video files are stored locally)

## Project Structure

```text
网站开发作业/
├─ index.html
├─ pages/
│  ├─ page1.html
│  └─ detail/
│     ├─ k-on.html
│     ├─ mygo.html
│     ├─ girls-band-cry.html
│     ├─ ave-mujica.html
│     ├─ darling-in-the-franxx.html
│     ├─ makeine.html
│     ├─ makeine-anna.html
│     ├─ makeine-lemon.html
│     ├─ makeine-chika.html
│     ├─ makeine-koto.html
│     ├─ makeine-yumeko.html
│     ├─ makeine-kaju.html
│     ├─ arcane-s1.html
│     └─ arcane-s2.html
├─ assets/
│  ├─ css/
│  │  ├─ style.css        # Global base: variables, reset, starfield, theme colors
│  │  ├─ home.css         # Landing page styles
│  │  ├─ page1.css        # Collection wall styles
│  │  ├─ detail.css       # Shared detail-page base: body, card, title, back button
│  │  ├─ band.css         # Video detail pages
│  │  ├─ synopsis.css     # Synopsis detail pages
│  │  └─ cast.css         # Character map page
│  ├─ fonts/
│  │  ├─ PressStart2P-Regular.ttf
│  │  ├─ PixelifySans-Regular.woff2
│  │  └─ PixelifySans-Bold.woff2
│  └─ img/
│     ├─ hero.svg         # Pixel-art cover on the landing page
│     ├─ makeine-cast.webp # Group photo used by the character map
│     └─ posters/         # Eight local poster images
└─ README.md
```

## Getting Started

No installation is required.

1. Open `index.html` in any modern browser (Chrome, Edge, Firefox or Safari), or
2. Open the project folder in an IDE such as PyCharm, right-click `index.html` and choose **Open in Browser**.

All internal navigation uses relative paths, so the site can also be served from any static hosting service without configuration.

## CSS Design Notes

### Layer order

All pages load `style.css` first, then their page-specific stylesheet:

| Page type | Stylesheets |
| --- | --- |
| Home | `style.css` → `home.css` |
| Collection wall | `style.css` → `page1.css` |
| Video detail | `style.css` → `detail.css` → `band.css` |
| Synopsis detail | `style.css` → `detail.css` → `synopsis.css` |
| Character map | `style.css` → `detail.css` → `cast.css` |

### Layout choices

- The landing page centers its card with Flexbox on `body` (`justify-content` and `align-items`).
- The collection wall and detail pages use `max-width` plus `margin: 0 auto` to center the content column.
- The collection grid uses CSS Grid with `repeat(4, 1fr)` and switches to `repeat(2, 1fr)` below `900px`.
- Posters use `aspect-ratio: 2 / 3` and `object-fit: cover` so images fill their cards without distortion.
- The responsive breakpoints are `900px` and `480px` for the collection wall, and `520px` for the home and synopsis pages.

### Pixel-style details

- Titles use multi-layer `text-shadow` copies in four directions to create a hard outline, plus a bottom-right offset shadow.
- The starfield `.stars` is a fixed, full-screen layer with `pointer-events: none`, so it never blocks clicks on links or buttons.
- The star twinkle animation uses `steps(2, end)` to produce a blinking effect instead of a smooth fade.
- Hover animations also use `steps(...)` for a retro, frame-by-frame feel.
- The `Pixelify Sans` face is used for long English paragraphs because it remains readable at body-text sizes.

## Asset Credits

- **Fonts**: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) and [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans), both licensed under the SIL Open Font License.
- **Posters, cover illustration and group photo**: collected from public sources and used for educational, non-commercial purposes only.
- **Videos**: embedded from Bilibili using the official player; all rights belong to the original creators and copyright holders.

## Notes

This is a front-end learning project focused on HTML and CSS. It intentionally does not use JavaScript. Future improvements could include Git version control, a favicon, meta descriptions, accessible focus styles, image compression, and a unified detail-page template.
