# Indie Ridge prototype

Clickable prototypes of the homepage in two versions, and of The Crow product page in three options: details drawer, accordion details and gallery grid. Each page is responsive: desktop layout on a computer, mobile layout on a phone.

- `index.html` — landing page linking every page
- `home.html` — homepage version 1; add `?version=alt` for tabbed best sellers
- `home-v2.html` — homepage version 2
- `home-r3.html` — homepage round 3; `css/hp3.css` holds its changes on top of `hp.css`, `hp2.css` and `r3.css`
- `menu.html` — mega menu on the round 2 homepage: hover Shop All on desktop, tap the menu icon on mobile
- `collection.html` — review page for the collection page (PLP)
- `plp.html` — Shop All, 4 across; add `?collection=boots`, `mens` or `womens` for a collection page, 3 across
- `cart.html` — review page for the cart drawer
- `search.html` — review page for search; `plp.html?q=boots` is the search results page
- `css/overlays.css`, `js/overlays.js` — the cart drawer and search overlay on the round 2 pages; add `?cart=open`, `?cart=empty` (with `&account=in` for logged in) or `?search`, `?search=boots` to open one
- `round3.html` — product page round 3; add `?gender=womens` for the women's page with size 10 sold out, `?drawer=version` to open the drawer at Version notes. `css/r3.css` holds its changes on top of `pdp3.css` and `r2.css`
- `drawer.html`, `accordion.html`, `gallery.html` — add `?gender=womens` to open the women's page with size 10 sold out
- `assets/` — product images, video and Helvetica Now Display font files
- `css/`, `js/` — styles, React 18 and the small renderer that runs the page templates

Static files only: GitHub Pages serves them from the `main` branch root.
