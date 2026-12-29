# BUILD.md: 2026年度 診療報酬改定 白書

This repo is one static document, not an app: no build, server code, data or secrets. Most sections of the fleet's build-doc standard (canon skill `build-standards`) are therefore N/A.

This repo is public, and the site publishes the whole repo root, **this file included**. Account, project and access details stay in the owner's private record.

## 1. Overview

last verified: 2026-12-16 (repo, account snapshot)

A white paper on Japan's 2026 medical fee revision (imaging and tests), by Gloversal, Inc. Subject and sources: [README.md](README.md). The live URL is in the private record.

## 2. Topology

last verified: 2026-12-16 (account snapshot)

One Cloudflare Pages project, connected to this repo. Page: `index.html`. Headers: `_headers`. The Markdown and Word files are the source texts.

## 3. Hosting & platform

last verified: 2026-12-16 (account snapshot)

Cloudflare Pages: production branch `main`, no build command, output is the repo root. No Functions or bindings.

## 4. Data stores

N/A: none.

## 5. DNS & network

No custom domain. Access settings: private record.

## 6. Auth

N/A in this repo: the page has no sign-in of its own.

## 7. Secrets & environment

N/A: none. The Pages project has no variables either.

## 8. Payments

N/A: none.

## 9. Third-party APIs & services

last verified: 2026-12-16 (code)

Google Fonts, loaded by the reader's browser. No credential.

## 10. Build & deploy pipeline

last verified: 2026-12-16 (account snapshot). Rollback: not run

- **Every merge to `main` goes live**, and so does every file added to the repo. Pull request branches get a preview deployment.
- Check, run in `.github/workflows/ci.yml` on every pull request and on `main`: `node .github/scripts/check-sources.mjs`
- Rollback: choose an earlier deployment in the Pages dashboard, or revert the commit.

## 11. Local dev quick start

Open `index.html` in a browser. `_headers` has no effect there, so gap 1 below does not show.

## 12. Operational runbook

N/A beyond opening the page after a merge.

## 13. Reconstruction checklist

last verified: never (not rehearsed)

1. Create a Pages project from this repo with the settings in section 3.
2. Restore the access settings from the private record **before** sharing the URL.
3. Open the page and check fonts, tables and links.

## Obfuscation baseline

last verified: 2026-12-16 (source files)

The lightest tier would apply, but there is nothing to protect: the text is public in this repo, and the only script (about 60 lines) handles the back-to-top button and section links. No secrets and no source maps. It ships readable, with section comments and one `console.error`. Minifying would hide nothing and would need a build step, so none is proposed.

## Known gaps

1. **The page's script is probably blocked.** The policy in `_headers` is `default-src 'self'` without a `script-src`, which does not allow inline scripts. The back-to-top button and section links would then not work. Not checked on the live page. Fix: move the script to a file such as `page.js` and load it with `<script src="/page.js"></script>`.
2. `<link rel="canonical" href="">` is empty.
3. Everything in the repo is published, including the working text and the Word file. To publish only the page, move it to its own folder and make that folder the Pages output directory.

## 14. Last verified

Overall: **2026-12-16**, against commit `5650310` and a read-only account snapshot. Not checked: the live page, rollback, section 13.
