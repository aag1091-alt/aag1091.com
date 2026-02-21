# aag1091.com — Experiments playground

A Jekyll site that **describes** each experiment and **links** to live apps on subdomains. The main domain (www.aag1091.com) serves this index; each experiment runs at `{subdomain}.aag1091.com` (e.g. `tik-tokenizer.aag1091.com`).

## Structure

- **Home** — recent experiments and link to full list.
- **Experiments** — searchable list; each item links to:
  - A page on this site (description, tech, notes),
  - The live app at `https://{subdomain}.aag1091.com` when deployed.

Add a new experiment by creating a file in `_experiments/` with front matter:

```yaml
---
layout: experiment
title: "My Experiment"
subdomain: my-experiment   # → my-experiment.aag1091.com
date: 2025-02-21
---
```

Content below the front matter is the description (Markdown).

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000.

## Hosting (not decided yet)

- **This repo (www / root):** Any static host works: GitHub Pages, Netlify, Vercel, Cloudflare Pages. Point the root domain (e.g. `www.aag1091.com` or `aag1091.com`) here.
- **Subdomains (each experiment):** Options when you’re ready:
  - **Vercel / Netlify:** One repo per experiment, or a monorepo with one project per subdomain; configure custom subdomains in DNS and in the host dashboard.
  - **GitHub Pages:** Separate repo per experiment, each with a CNAME like `tik-tokenizer.aag1091.com`.
  - **Single app with paths:** Alternatively, you could serve experiments as paths (e.g. `www.aag1091.com/tik-tokenizer`) from one app and skip subdomains until you need them.

This repo stays as the “directory” of experiments; where you host each app is independent.
