# Personal site — Raghav Bharadwaj

Live at **<https://raghavbhardwaj24.github.io/portfolio/>**

A static single page with no build step and no third-party requests. GitHub Pages serves it straight from the `main` branch.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: markup, styles in `<head>`, and the script at the bottom that runs the replay, counters, filters and timeline |
| `404.html` | Shown for any missing page under `/portfolio/` (uses absolute `/portfolio/...` paths for that reason) |
| `og.png` | 1200 × 630 preview image shown when the link is shared on LinkedIn, Slack, WhatsApp and similar |
| `img/` | Screenshots of the two live demos, shown in their project rows |
| `fonts/` | Atkinson Hyperlegible Next and Mono, self-hosted, with their licence (`OFL.txt`) |
| `robots.txt` | Allows search engines to index the site |

## Making edits

Edit `index.html` and commit to `main`. Pages redeploys in about a minute.

| What | Where to look in `index.html` |
|---|---|
| Name, tagline, intro, Now / Before / Open to | `<div class="wrap hero">` → `.intro` |
| Replay questions | the `.chips` buttons inside `<section id="demo">` |
| Replay steps and answers | the `SCENARIOS` object in the script at the bottom. Each step's `on` list names the diagram parts to light up: `n-...` for boxes, `e-...` for arrows. `judges` lists the example judges shown under the answer: `1` for pass, `0` for fail |
| Measured outcomes | `<section id="impact">`; each number appears twice in a `.readout`, as `data-to` and as the visible text |
| Projects | `<section id="work">`; each `.row` has a `data-tags` list that decides which filter buttons show it. If you add or remove a row, update the count in the section intro and in `#filter-status` |
| Career timeline | `<section id="career">`: one `.t-tab` link and one `.t-panel` per point on the line. `data-default` marks the one shown first |
| Skills | `<section id="toolkit">` |
| Certification | the hero's `.status` list, the UCL career panel, and `hasCredential` in the JSON-LD block |
| Links that act | `data-play="name"` starts that replay; `data-open="panel-id"` opens that project row |
| Email, LinkedIn, CV | `<section id="contact">`, the top bar and the hero buttons |
| Search-result and link-preview text | the `<meta>` tags and the JSON-LD block in `<head>` |
| Colours | the `:root` block at the top of `<style>` |

Colour carries meaning on this page, so keep it consistent when you add things:

- **Cyan** (`--cyan`) is for system paths and anything you can click.
- **Yellow** (`--caliper`) is for measured results and the current selection.

The page reads fine without JavaScript: every project and career panel is open, and the replay explains itself in one sentence. Motion is switched off for visitors who ask their system for reduced motion.

## Keeping client work public-safe

Case studies describe architecture and decisions only, and the replay uses made-up data and example judges. Before adding anything from a work document, take out:

- client and internal platform names
- internal API routes, service accounts and identities
- table, job and tool identifiers
- colleagues' names
- access, security and approval details

## Adding your CV as a download

The Contact section has an **Ask for my CV** button that opens an email. To serve the PDF instead:

1. Add the CV to the repo root as `cv.pdf`.
2. In `index.html`, find `DEPLOY NOTE` (it appears once, in the Contact section).
3. Change the link under it to `href="cv.pdf"` and its text to `Download my CV`.

The CV includes your phone number, which would then be public.

## Updating the link-preview image

`og.png` is linked by its full URL in `<head>` (`og:image`). If you change your title, tagline or headline numbers, update the image so previews match. LinkedIn caches previews, so after a change, run the page through LinkedIn's Post Inspector to refresh it.

## Notes

- **No external requests.** Fonts are served from `fonts/`; there are no trackers or cookies.
- **Dark only.** Printing switches to a light, single-column layout with every panel open.
- **Custom domain:** add a `CNAME` file containing the domain and point DNS at GitHub (Settings → Pages → Custom domain). Then update the `canonical`, `og:url` and `og:image` addresses in `<head>`, and the `/portfolio/` paths in `404.html`.
