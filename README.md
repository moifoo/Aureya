# Auréya

Static restaurant site (plain HTML + CSS, no build step). Open `index.html` in a browser.

## Structure

```
index.html  about.html  menu.html  reservation.html
css/
  base.css         design tokens (colours, max width) + page background/text defaults
  layout.css       header, nav and footer (identical on every page)
  home.css  about.css  menu.css  reservation.css      page-specific styles
images/
  brand/           favicon, home hero
  about/           About page banner
  awards/  team/
  menu/            starters, mains, breads-sides, desserts, drinks, combos
```

Each page loads `base.css`, then `layout.css`, then its own file.


