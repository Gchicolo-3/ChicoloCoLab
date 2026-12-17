# Chicolo CoLab

This repo holds two separate things that deploy as two separate Vercel projects:

| Folder | What it is | Vercel project | Root Directory |
| --- | --- | --- | --- |
| repo root (`index.html`) | Static CoLab marketing page | chicolo-co-lab | repo root |
| `intake/` | Next.js client intake app | colab-intake | `intake` |

## What the marketing project must not serve

The marketing project is a plain static deploy, so by default it serves every file in the repo, `intake/` included. The root `vercel.json` stops that. Its `routes` run before the filesystem and return 404 for:

- anything under `/intake`, matched case-insensitively (client configs, intake source, `.env.example`, and so on)
- any path ending in `.md` (internal docs, READMEs)
- `/vercel.json` itself
- any dotfile or dot folder (`/.env`, `/.gitignore`, and so on). This also blocks `/.well-known/`; if the marketing site ever needs a file there, add an allow rule above this one.

The only file the marketing project is meant to serve is `index.html`. New internal docs or configs should never go at the repo root; if one has to, add a block rule here in the same commit.

Each block rule also rewrites to a path that does not exist (`/__blocked_not_found`), so the original file body is never sent, even with a 404 status.

`routes` cannot be combined with `headers`, `redirects`, `rewrites`, `cleanUrls` or `trailingSlash` in the same `vercel.json`. Anything added here later has to use `routes` as well.

Vercel reads `vercel.json` only from a project's Root Directory. The colab-intake project uses `intake/` as its Root Directory, so this file does not apply to it. Do not add a root `.vercelignore`; that broke the intake build before (see commit 69f2297).

### Verify before merging any change to `vercel.json`

On the PR's preview deployment of **both** projects:

1. Marketing preview: `/` loads normally, and `/intake/configs/gerardo.json`, `/intake/README.md`, `/README.md` and `/colab-pricing-structure.md` all return 404 with no file contents.
2. Intake preview: a real client link (`/intake/<token>`) and `/admin` still load, and saving an answer still works. The intake app's own client URLs live under `/intake/`, so if this file ever applied to the intake project it would break every client link. That is the main thing to rule out.

## Planned

- Move the marketing site into `site/` and set the marketing project's Root Directory to `site`. This needs a Vercel settings change made by hand at the same time as the merge.
- Move client configs (`intake/configs/*.json`) out of the repo and into the database.
