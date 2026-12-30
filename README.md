# aag1091.com — Experiments playground

A Jekyll site that **describes** each experiment and **links** to live apps on subdomains. The main domain (www.aag1091.com) serves this index; each experiment runs at `{subdomain}.aag1091.com` (e.g. `tik-tokenizer.aag1091.com`).

## Structure

- **Home** — all experiments, newest first.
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

Omit `subdomain` for a notebook without a live demo. Both lists use the same collection and shared template.

Content below the front matter is the description (Markdown).

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000.

## Hosting

Pushing to main builds and deploys the directory to GitHub Pages. Project subdomains deploy separately.
