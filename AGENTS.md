# AGENTS.md

## Hugo Blog - Key Facts

### Setup
```bash
git submodule update --init --recursive  # Required after clone
```

### Local Development
```bash
hugo server --buildDrafts
```

### Content Creation
```bash
hugo new content posts/[YYYY-MM-DD-slug-in-english]/index.en.md   # English post
hugo new content posts/[YYYY-MM-DD-slug-in-english]/index.pt.md  # Portuguese post
```

### Hugo Version
- Uses **Hugo Extended** (required for PostCSS/SCSS processing)
- CI uses version `0.146.0` (defined in `gh-pages.yml`)

### Content Structure
- Posts: `content/posts/[YYYY-MM-DD-slug-in-english]/index.[en|pt].md`
- Page bundles with index files for multilingual support
- Frontmatter `slug` is language-specific: use English slug for `index.en.md`, Portuguese slug for `index.pt.md`
- `draft: false` required to publish
- **Internal links:** Use `slug` from frontmatter, not directory name. Portuguese posts: `/posts/slug/`, English posts: `/en/posts/slug/`

### Deployment
- Automated via GitHub Actions on push to `main`
- Builds to `./public/` directory
- Ignores changes to `images/**`, `LICENSE`, `README.md`

### Publishing Time
- **New articles go live on Sunday at 12:00 BRT.** Set `date: YYYY-MM-DDT12:00:00-03:00` in both languages.
- **Trigger the build yourself between 12:00 and 12:30 BRT** (a push to `main` or a manual run of `gh-pages.yml`), only with the owner's go-ahead. Hugo skips future dates at build time, and GitHub starts the scheduled build hours late: the article dated 2026-12-06 10:00 only went live at 19:21.
- **Then refresh the hub:** once the article is in the English feed (`/en/posts/index.xml`), run `gh workflow run latest.yml -R omatheusmesmo/omatheusmesmo.dev`, also with the owner's go-ahead. The hub's own schedule runs hours late too.
- **If noon is missed, publish as soon as possible the same day.** The automatic newsletter only sends from 10:00 to 17:00 BRT.
- **Basis:** Matomo, 2026-11-20 to 2026-12-26 (555 visits, Brazil 160). 12:00 to 15:00 is the busiest three-hour slot for readers in Brazil from Monday to Saturday (22 readers, against 12 from 09:00 to 12:00). On Sundays it ties with 15:00 to 18:00 in Brazil (10 each) and leads with all countries counted (26 against 15). The sample is small and one article (2026-12-13) dominates it, so check again at the end of March 2027.

### CI Artifacts
- The newsletter and the profile README (`omatheusmesmo/omatheusmesmo`) live in a separate repo, `omatheusmesmo/newsletter`, and both read the published RSS feeds (blog and YouTube). Nothing in this repo sends email or edits the profile.

### Hugo Config (hugo.toml)
- **Default language:** Portuguese (`pt-br`)
- **Permalink format:** `/posts/:slug/`
- **Image processing:** Lanczos resampling, quality 75, smart anchoring
- **Goldmark:** `unsafe = false` — raw HTML not allowed in markdown
- **Comments:** Disqus enabled (`params.comments.enabled`)

### Custom Overrides
- **`assets/css/extended/custom.css`:** Custom styles (minified + fingerprint)
- **`layouts/partials/extend_head.html`:** Adds custom CSS, Schema.org JSON-LD on homepage, preloads first post cover, CSP header
- **`layouts/_default/_markup/render-image.html`:** Converts images to WebP with srcset (720w + original)
