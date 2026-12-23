# AA Signature Homes

Static website for AA Signature Homes — UK home renovation and design-and-build
(extensions, loft conversions, full house refurbishments, kitchens, bathrooms
and bespoke joinery).

## Clean URLs

Every page has a clean, WordPress-style URL. Each route is a folder with its
own `index.html` (same app shell, correct page on fresh load/refresh, asset
paths adjusted for folder depth), so direct links and refresh work on
GitHub Pages with no server rewrites. `404.html` is the fallback copy for
unknown paths. Old hash URLs (`#/about`) redirect to the clean URL.

| Route | Page |
| --- | --- |
| `/` | AA Signature Homes — Your Home. Your Vision. Our Signature. |
| `/about/` | About |
| `/services/` | Services |
| `/services/house-extensions/` | House Extensions |
| `/services/loft-conversions/` | Loft Conversions |
| `/services/full-house-refurbishments/` | Full House Refurbishments |
| `/services/kitchens/` | Kitchen Renovations |
| `/services/bathrooms/` | Bathroom Renovations |
| `/services/joinery/` | Bespoke Joinery & Finishing |
| `/projects/` | Projects |
| `/projects/rear-extension/` | Rear Extension |
| `/projects/garden-room-extension/` | Garden Room Extension |
| `/projects/loft-bedroom/` | Loft Bedroom |
| `/projects/loft-suite/` | Loft Suite |
| `/projects/period-home-refurbishment/` | Period Home Refurbishment |
| `/projects/living-room-transformation/` | Living Room Transformation |
| `/projects/open-plan-kitchen-diner/` | Open-Plan Kitchen-Diner |
| `/projects/timber-kitchen/` | Timber Kitchen |
| `/projects/family-bathroom/` | Family Bathroom |
| `/projects/statement-bathroom/` | Statement Bathroom |
| `/projects/fitted-wardrobe/` | Fitted Wardrobe |
| `/projects/walk-in-dressing/` | Walk-In Dressing |
| `/process/` | Process |
| `/contact/` | Contact |
| `/privacy-policy/` | Privacy Policy |
| `/terms/` | Terms & Conditions |

## WordPress / Elementor conversion notes

- Route slugs match WordPress page slugs 1:1 (`/about/`, `/services/kitchens/`,
  `/projects/rear-extension/`, …) — create a Page per route, set permalinks
  to "Post name", and the URLs carry over unchanged.
- Each page is a `<main data-template="…">` landmark; the homepage is built
  from named `<section data-section="…">` blocks (hero, services, about,
  stats-types, showreel, spaces, process-promise, team, testimonials, faq,
  inquiry), each marked with `<!-- Section: Name -->` comments — one
  Elementor section per block.
- Header, mobile menu and footer are identical template parts on every page
  (`data-template-part="header|mobile-menu|footer"`) — map to the Elementor
  Theme Builder header/footer or `header.php` / `footer.php`.
- CSS in the single `<style>` block is organised by section with comments;
  JS is vanilla and section-scoped. No build step, no backend.

## Structure

- `index.html` + one folder per route (see table), `404.html` fallback
- `assets/` — images, video, logo and favicons
- `sitemap.xml`, `robots.txt`

## Run locally

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/about/
```
