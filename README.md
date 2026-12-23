# AA Signature Homes

Static website for AA Signature Homes — UK home renovation and design-and-build
(extensions, loft conversions, full house refurbishments, kitchens, bathrooms
and bespoke joinery).

## Structure

- `index.html` — the whole site (home, about, services, process, projects and
  contact pages are hash-routed views inside this one file)
- `assets/` — images, video, logo and favicons referenced by `index.html`

There is no build step and no backend.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Deploy as a static site (for example on Vercel: import the repository, leave
the framework preset as "Other", no build command, output directory `.`).
