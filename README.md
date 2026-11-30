# crmc-static

Static website for the Christian Rock and Mountain Club, served at
https://www.crmc.org.uk by GitHub Pages.

The site was converted from WordPress in October 2026. It is plain HTML with
no build step and no admin panel: edit the HTML files directly.

## Layout

| Page | File |
|---|---|
| Home | `index.html` |
| Events | `events/index.html` |
| What We Do | `activities/index.html` |
| Who's Who | `about/index.html` |
| How To Join | `join/index.html` |
| Contact Us | `contact/index.html` |
| Privacy | `privacy/index.html` |

Theme CSS/JS and images live under `wp-content/` (kept from the WordPress export).
`CNAME` sets the custom domain and `.nojekyll` stops GitHub processing the files;
leave both in place.

## Publishing

1. Make changes on a branch.
2. Open a pull request into `main` and merge it.
3. GitHub Pages republishes within a minute or two. Check the live page.

The domain is registered with AWS; DNS points at GitHub Pages.

## Updating the events page

The events coordinator emails an events update (PDF) to members a few times a
year. To apply it:

1. Edit the content block in `events/index.html` (inside `<div class="entry-content clear"`).
   Each event is one `<p>`: bold title line with date and name, then
   Location, description, Cost, and "To book contact <name>".
2. Remove events that have already happened.
3. Keep `events.crmc25@gmail.com` as the contact address for every event rather
   than leaders' personal addresses, which the PDF includes.
4. Check the PDF against the covering email; they occasionally disagree on dates.
   Check dates fall on the expected weekday (weeks run Saturday to Saturday,
   weekends Friday to Monday).
5. Preview locally: `python3 -m http.server` in the repo root, then open
   http://localhost:8000/events/.
6. Publish as above, then reply to the coordinator to say the website is updated.
