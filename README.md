# Nodrits Blog

The **Nodrits Solutions blog** — articles on web development, AI tools and workflows. A fast static site (plain HTML) deployed on Vercel.

**Live:** https://nodrits-blog.vercel.app

## What's inside

- `index.html` — blog home
- `posts/` — blog posts (one HTML file per post)
- `sitemap.xml` + `robots.txt` — SEO basics
- `vercel.json` — deployment config and security headers
- Google Search Console verification file

## Run locally

Serve the folder with any static server, for example:

```bash
npx serve .
```

Then open the local URL in your browser.

## Writing a post

Add a new HTML file in `posts/`, link it from `index.html`, and add its URL to `sitemap.xml`.

## License

MIT — see [LICENSE](LICENSE).
