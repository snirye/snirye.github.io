# Resume site

A GitHub Pages-ready resume built with Jekyll and the [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) remote theme.

## Local preview

Use Ruby 3.1.7 (the version pinned in `.ruby-version`) and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open <http://localhost:4000> in a browser.

The resume content is in [`index.md`](index.md), and site-wide settings and contact links are in [`_config.yml`](_config.yml). The current copy is intentionally placeholder content until the resume context is provided.

## Web analytics (optional)

The site supports [Cloudflare Web Analytics](https://developers.cloudflare.com/web-analytics/get-started/) without changing DNS or leaving GitHub Pages. It reports aggregate visits, page views, referrers, devices, countries, and performance. The beacon is enabled when a public site token is configured; clear the token to disable it.

1. Open [Cloudflare Web Analytics](https://dash.cloudflare.com/?to=/:account/web-analytics), choose **Add a site**, and enter `snirye.github.io` as the hostname. No DNS change or proxy is needed.
2. Copy the public site token from the `data-cf-beacon` JSON in **Manage site** (not a Cloudflare API key or account secret).
3. Set `analytics.cloudflare_token` in `_config.yml` to that token. The token is public and will appear in the rendered HTML. Commit it only if you intend to enable analytics.
4. Deploy through the usual GitHub Pages workflow. Visit the site, then check the browser Network tab for the Cloudflare beacon and the dashboard for new activity (there can be a delay). Analytics starts at activation, not retroactively.

To disable it, clear the token. The theme only renders analytics in production, and a page can opt out with `analytics: false` in its front matter. Use the dashboard's privacy controls and disclose analytics where appropriate.
