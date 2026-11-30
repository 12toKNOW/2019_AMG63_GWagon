# 2019 Mercedes-AMG G 63 — private sale page

Single static page, no build step.

```
index.html   the whole page
img/         8 photos
```

Asking price: **$119,072** (search `119,072` in `index.html` — two places).
Contact block matches the Chestnut House page — 334.750.2005 / dewayne.searcy@gmail.com.

## Deploy

Repo: `github.com/12toKNOW/2019_AMG63_GWagon`

**Settings → Pages → Source: Deploy from a branch → `main`, `/ (root)` → Save.**
Live in a minute or two. Because the 12toKNOW account's main site uses the custom domain
`12toknow.ai`, the page will resolve at:

```
https://12toknow.ai/2019_AMG63_GWagon/
```

(`https://12toknow.github.io/2019_AMG63_GWagon/` redirects there.) The path is
case-sensitive — capital G, capital W.

### Optional — a nicer URL (`gwagon.12toknow.ai`)

1. Add a file named `CNAME` to this folder containing one line: `gwagon.12toknow.ai`
2. DNS: add a `CNAME` record `gwagon` → `12toknow.github.io`
3. Repo **Settings → Pages → Custom domain** → `gwagon.12toknow.ai`, then tick *Enforce HTTPS*.

## Photos

Save a new photo over the old one with the same file name and re-upload `img/`.

| File | Use | Reshoot? |
|---|---|---|
| `hero.jpg` | Big top photo | **Yes** — daylight, front three-quarter, landscape |
| `side.jpg` | Profile + full-width band | **Yes** — straight side profile, daylight |
| `rear.jpg` | Spare-wheel cover | Daylight helps |
| `wheel.jpg` | Wheel / red caliper | Daylight helps |
| `console.jpg` | Walnut console | Clear the cable and clutter off the console first |
| `front-seats.jpg`, `rear-seats.jpg`, `cockpit.jpg` | Interior | Fine as is |

Location (GPS) data has been stripped from every photo in `img/`. If you add photos yourself,
re-export them without location data first.

## Still open

- **Coverage section:** end dates / mileage for the Extended Limited Warranty, Prepaid
  Maintenance, and the five protection plans. The page currently says remaining coverage is
  being confirmed.
