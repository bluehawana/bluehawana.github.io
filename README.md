# Harvad Li - portfolio website

Source of [bluehawana.com](https://bluehawana.com), the personal portfolio site of Harvad Li: resume, project pages, demos and a blog that mirrors his LinkedIn posts.

## Features

- Static site in plain HTML, CSS and JavaScript, no build step
- Homepage with project highlights and a GitHub repository list loaded from the GitHub API
- Resume, about and contact pages
- Project and demo pages (for example the in-car apps, CoDriver, SmrtMart and an EPUB reader)
- Blog page fed by LinkedIn posts stored in `_data/linkedin-posts.json`

## LinkedIn post sync

A scheduled GitHub Actions workflow (`.github/workflows/linkedin-sync.yml`, weekday mornings and evenings) runs `automated-linkedin-sync-linkedinscraper.js`, which fetches recent posts through a third-party LinkedIn data API and commits the updated JSON back to the repository. It needs the repository secrets `RAPIDAPI_KEY`, `SCRAPINGDOG_API_KEY` and `LINKEDIN_PROFILE_URN`.

## Project structure

```
index.html      homepage
pages/          resume, about, blog, contact, demos
projects/       project showcase pages
css/, js/       styles and scripts
_data/          synced LinkedIn posts and sync reports
cf-deploy/      output directory for Cloudflare Pages
workers/        Cloudflare Worker for LinkedIn sync
```

The root also holds many one-off LinkedIn sync and test scripts and setup notes from development.

## Running locally

```bash
git clone https://github.com/bluehawana/bluehawana.github.io.git
cd bluehawana.github.io
python3 -m http.server 8000     # or: npx serve .
```

Then open `http://localhost:8000`.

## Deployment

The live site is served through Cloudflare (`wrangler.toml`, `cf-deploy/`). The repository also contains Netlify, Firebase and GitHub Pages configuration from earlier setups.

## License

MIT License - Feel free to use as inspiration for your own portfolio.

## Contact

- [LinkedIn](https://linkedin.com/in/hzl)
- [GitHub](https://github.com/bluehawana)
