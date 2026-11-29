# AURÉYA

> *Tradition • Craft • Innovation*

A multi-page website for **Auréya**, a fictional Indo-Western fine dining restaurant in New Delhi. Browse the menu, read the restaurant's story, meet the team and request a table. Built with plain HTML and CSS, with no frameworks, no JavaScript and no build step.

**[▶ View it live](https://moifoo.github.io/Aureya/)**


![Home page](images/screenshots/home.png)
![Menu page](images/screenshots/menu.png)


## Features

- **Four pages** that share one header, nav and footer:
  1. **Home**: hero, promo banner, "Beyond the Plate" highlights, Chef's Selections carousel, guest reviews, awards and a newsletter sign-up
  2. **About**: the story behind the name, the restaurant's philosophy, origins, the team, an interiors gallery and a banner slideshow
  3. **Menu**: six sections with photos and prices, plus a downloadable PDF menu
  4. **Reservations**: booking form, opening hours, contact details and an embedded map
- **Full menu**: Bites & Beginnings, Main Attractions, Complements, Sweet Notes, Spirited Creations and Special Pairings (combos).
- **Pure-CSS motion**: scrolling promo marquee, looping dish carousel and fading slideshows, all done with CSS keyframes.
- **Responsive layout**: CSS grid and media queries adapt each page to phones and tablets.
- **Accessibility**: skip-to-content link, `aria-current` on the active nav item, labelled form fields, hidden labels for icon-only inputs, `aria-hidden` on the carousel's duplicate cards, and a `prefers-reduced-motion` fallback that turns animations off.
- **Dark and gold theme**: a charcoal background with goldenrod accents, set in Playfair Display and Inter.

## Pages

| Page | File | What's on it |
| --- | --- | --- |
| Home | `index.html` | Hero, promo marquee, highlights, Chef's Selections, reviews, awards, newsletter |
| About | `about.html` | Name origin, philosophy, origins, team profiles, interiors gallery |
| Menu | `menu.html` | Starters, mains, breads and sides, desserts, drinks, combos, PDF download |
| Reservations | `reservation.html` | Booking form, hours, contact details, Google Maps embed |

## Tech stack

- HTML5 and CSS3 (custom properties, grid, flexbox, keyframe animations)
- Google Fonts: Playfair Display and Inter
- WebP images for photos, with a few JPGs for large banners
- Google Maps embed on the Reservations page

## Running locally

No install is needed. Clone the repo and open `index.html` in a browser:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
```

Or serve it with any static server:

```bash
npx serve .
# or use the "Live Server" extension in VS Code
```

## Project structure

```
├── index.html  about.html  menu.html  reservation.html
├── Menu.pdf             downloadable menu (linked from menu.html)
├── css/                 styles split by concern
│   ├── base.css         design tokens (colours, max width, fonts) + page defaults
│   ├── layout.css       header, nav and footer (identical on every page)
│   ├── home.css         home page
│   ├── about.css        about page
│   ├── menu.css         menu page
│   └── reservation.css  reservation page
└── images/
    ├── brand/           favicon, home hero
    ├── home/            highlight cards and slideshow
    ├── about/           banner and slideshow
    ├── interior/        interior gallery
    ├── awards/          award badges
    ├── team/            staff portraits
    └── menu/            starters, mains, breads-sides, desserts,
                         drinks, combos, slideshow
```

## How it works

Every page loads three stylesheets in the same order: `base.css`, then `layout.css`, then its own file. Shared pieces (the header, nav and footer) look the same everywhere because they live in `layout.css`, and the colours and fonts come from the variables in `base.css`:

```css
:root {
  --bg: #1c1c1c;
  --accent: goldenrod;
  --maxw: 1200px;
  --font-body: 'Inter', sans-serif;
  --font-display: 'Playfair Display', serif;
}
```

To retheme the whole site, change the variables in `base.css`.

The home page's dish carousel loops by repeating its cards a second time. The repeated cards carry `aria-hidden="true"` so screen readers only read each dish once.

## Editing content

- **Menu items**: copy an existing dish block in `menu.html`, then update the image path, name, description and price. Add the photo to the matching folder under `images/menu/`.
- **Team members**: add a portrait to `images/team/` and copy a profile card in `about.html`.
- **Opening hours, address and contact details**: these are repeated in the footer of every page and on `reservation.html`, so update all of them together.
- **PDF menu**: replace `Menu.pdf` in the project root and keep the filename.

## Credits

- Fonts: [Google Fonts](https://fonts.google.com)
- Map: [Google Maps](https://www.google.com/maps)
- Auréya is a fictional restaurant. The team, reviews, awards and contact details are for demonstration only.