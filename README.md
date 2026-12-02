# bluemlicloudworks.ch

Public website of **bluemli cloudworks** — an AI-native one-person company in Switzerland.

## Principle: docs-as-code

This site follows the **docs-as-code** principle:

- Content lives as plain files (HTML/Markdown) in Git — no CMS, no database, no proprietary editor.
- Every change is a commit: full history, diffable, revertible, reviewable.
- The site is readable and writable by both humans and AI agents — any LLM can load the whole repository as context.
- Zero vendor lock-in: the files render anywhere and can be moved to any static host in minutes.

## Stack

- Plain HTML + CSS, no build step (intentionally — the simplest thing that works).
- Hosted on **GitHub Pages**, served from the `main` branch.
- Custom domain: `bluemlicloudworks.ch` (see `CNAME`).

## DNS setup (one-time, at the domain registrar)

Point the domain to GitHub Pages:

```
A     @      185.199.108.153
A     @      185.199.109.153
A     @      185.199.110.153
A     @      185.199.111.153
CNAME www    flourishingdata.github.io
```

Then enable "Enforce HTTPS" in the repository's Pages settings once the certificate is issued.

## Editing

Edit `index.html` (or future `.md` pages), commit, push — the site updates automatically.
