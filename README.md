# SF POPOS — Privately Owned Public Open Spaces map

An interactive map of San Francisco's **Privately Owned Public Open Spaces** (POPOS):
plazas, terraces, atriums, urban gardens, walkways and "snippets" that private
developers must keep open to the public (mostly downtown / the C-3 districts,
stemming from the 1985 Downtown Plan).

74 spaces are plotted on a Leaflet + OpenStreetMap map of San Francisco, with:

- colour-coded markers by category (Plaza, Urban Garden, Snippet, Terrace,
  Indoor Park / Atrium, Walkway, Urban Park, Other),
- a searchable, clickable sidebar list,
- category filter chips,
- detail popups (type, hours, seating, public-access status, description, and a
  "Directions" link to Google Maps).

It's a single self-contained `index.html` — the dataset is embedded inline, so
there are no build steps and no data fetch at runtime. Leaflet and the map tiles
load from public CDNs in the browser.

## View it

```sh
# from this folder
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just open `index.html` directly in a browser (it works from `file://` too,
since the data is inlined).

## Deploy it (any static host)

There's no backend, so any static host works:

- **Netlify / Vercel**: drag-and-drop this `sf-popos-map/` folder.
- **GitHub Pages**: serve this folder from a repo's Pages settings.
- **S3 / Cloudflare Pages / Surge**: upload `index.html` (+ `popos.json`).

## Tip / "Buy me a coffee" link

The header has a tip button. Until it's configured it just shows a reminder.
To wire in your own link, edit the `DONATION_URL` constant near the top of the
`<script>` block in `index.html`:

```js
const DONATION_URL = "https://www.buymeacoffee.com/yourhandle";
```

Any URL works — Buy Me a Coffee, Ko-fi, PayPal.me, a Stripe payment link, etc.

## Data

- `popos.json` — the cleaned dataset (name, address, lat/lon, type, category,
  hours, seating, accessibility, description).
- Source: San Francisco POPOS data originating from SF Planning / SPUR and
  published via [DataSF](https://data.sfgov.org/Culture-and-Recreation/Privately-Owned-Public-Open-Spaces/65ik-7wqd).
  Type labels were normalised into the eight categories above; obvious typos in
  the source (e.g. "Urban Gardem") were folded into the right category.

This is an independent project and is **not** affiliated with the City and
County of San Francisco. Map data © OpenStreetMap contributors.
