# ProGaming Arena — E-Sport Platform

A static multi-page website for a fictional e-sports platform, built as the first brief at YouCode: turning a single static page into a set of interconnected pages with shared navigation and organized content. The site content is in French.

**Live demo:** https://abd0id.github.io/project-esport/

## Pages

| Page | Content |
| --- | --- |
| `index.html` | Home: hero section, previews of the tournaments / teams / news sections, calls to action |
| `tournois.html` | Full list of tournaments with details |
| `equipes.html` | Grid of teams with ranking information |
| `actualites.html` | Full list of news articles |
| `contact.html` | Contact form (static demo — no submission handling) and contact information |

All five pages share the same header navigation, footer, and the single stylesheet `style.css`. Deployment to GitHub Pages is automated by `.github/workflows/static.yml`.

## Tech

- HTML5 (semantic structure, ARIA labels on sections and the form)
- CSS3 (`style.css`, shared across all pages)
- No JavaScript, no build step

## How to run

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
# then visit http://localhost:8000
```

## Author

Abdellah Idfath — [github.com/Abd0id](https://github.com/Abd0id)
