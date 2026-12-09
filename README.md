# demo-visitthunderbay

Working demo of the Simplified Travel plan generator inside a page that looks like Visit Thunder Bay's
[Itineraries & Tours](https://www.visitthunderbay.com/plan-your-trip/itineraries-tours/) section. Built on the Simplified Travel
[st-frontend-sdk](https://github.com/Simplified-Travel/st-frontend-sdk) (`plan-widget.js`, build of the SDK branch `feat/interests-question` (adds the interests question)).
It follows the same pattern as [demo-driftscape](https://github.com/Simplified-Travel/demo-driftscape).

Plain HTML, CSS and JavaScript. No build step. At launch the real page becomes a sub-page of visitthunderbay.com, so the site
chrome here is demo-only and the widget skin (`css/plan.css`, `js/templates.js`) is written to move into the real site.

This is a design demonstration, not a Visit Thunder Bay publication. The logos are loaded from visitthunderbay.com.

## Run

Needs the platform with a planner whose context is `visitthunderbay` (kiosk on, destination locked to Thunder Bay, Ontario) and its
experiences imported, plus a running itinerary generator and queue workers so generation completes.

```sh
cp config.local.example.js config.local.js   # points the page at your local platform (Sail) instead of dev
./startdev.sh                                # python3 -m http.server 5191
open http://localhost:5191/
```

`config.js` is committed: it points at the **development platform** and holds only public values. For local work,
`config.local.js` (git-ignored) overrides any of them; the page loads it only on `localhost`, `127.0.0.1` or `file://`.
Browsers cache these scripts, so hard-reload after changing either file. If `config.js` is missing, copy `config.example.js`.

### Interactive maps (optional)

Set `googleMapsKey` (and `googleMapId`; Google's `DEMO_MAP_ID` works while developing) in the config to give each day an interactive
Google map, as `st-app` has. The key is a browser key: restrict it to this site's addresses in Google Cloud, for example
`http://localhost:5191/*` and the deployed address. Without a key the widget's static map image is shown instead.

## Layout

| Path                    | What it is                                                                                                      |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- |
| `index.html`            | The page: Visit Thunder Bay header, title band, intro, `<main id="plan">` (the widget's root), tour-app band, footer. |
| `css/site.css`          | Page chrome in the site's colours and type (demo only). Barlow Condensed stands in for the site's licensed Korolev face. |
| `css/plan.css`          | The widget skin: tokens at the top, everything scoped to `#plan`.                                                |
| `js/templates.js`       | Replaces every widget template: survey, progress, actions, plan, day, activity, list, restart; the day map.     |
| `js/site.js`            | Mounts the widget in kiosk mode, runs the mobile menu, share confirmation and the interactive day maps.        |
| `vendor/plan-widget.js` | The SDK build.                                                                                                  |
| `assets/`               | The Driftscape banner shown on stops that are Driftscape experiences.                                           |

## How it works

1. The visitor sees the date form (arrive, depart), party size, budget and transport. The destination is locked in the planner.
2. **Build my plan** creates an anonymous visitor, creates the plan and starts it; progress and the generator's thoughts show in place.
3. The plan streams in below with a map per day, photos, links and a Driftscape banner on stops that are Visit Thunder Bay
   Driftscape experiences. Each stop has Replace stop; the bar above has Share and Restart.
4. Visible text says "plan"; the SDK's `transformText` rewrites the generator's "itinerary".
