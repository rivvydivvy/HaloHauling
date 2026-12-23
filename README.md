# Halo Hauling website

One-page website for Halo Hauling: roll-off dumpster rentals and debris hauling in the Bay Area, CA.

- **Preview:** https://rivvydivvy.github.io/HaloHauling/ (hidden from search engines)
- **Planned address:** gohalohauling.com (not connected yet)
- **Facts and open questions:** [docs/content-todo.md](docs/content-todo.md)
- **Design notes:** [docs/design-direction.md](docs/design-direction.md)
- **Original plan:** [docs/plan.md](docs/plan.md)

## Files
| File | What it is |
|---|---|
| `index.html` | The whole page: text, styles and scripts |
| `img/` | Photos and logos |
| `share.jpg` | Picture shown when the link is shared |
| `favicon.png` | Browser tab icon |

There is nothing to install or build.

## Branches
| Branch | Use |
|---|---|
| `landing-page` | The working website. Make changes here. |
| `gh-pages` | What the preview shows. Same page plus one `noindex` line. |
| `hero-test` | Saved hero versions for comparison (`hero-compare.html`) |
| `main` | Photo uploads and early planning notes |

## See it on your computer
Open `index.html` in a browser, or run this in the project folder and visit http://localhost:8123:

```
python -m http.server 8123 --bind 127.0.0.1
```

## Update the preview
A change on `landing-page` does not go live by itself. Copy `index.html`, `img/`, `favicon.png` and `share.jpg` to `gh-pages`, and keep this line in the `<head>` until launch:

```html
<meta name="robots" content="noindex">
```

## Quote form
The form opens the visitor's own email app, addressed to dispatch@gohalohauling.com. Confirm that address receives mail, or connect a form service, before launch.
