# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal fork of [Quartz](https://quartz.jzhao.xyz/) v5 (static-site generator for Obsidian-style notes) that publishes **Collectanea Ludorum Chartarum**, a collection of house rules for card/dice/tile games. Almost all code under `quartz/` is upstream; the fork's own material is:

- `content/` — the Obsidian vault that becomes the site (`content/Games/*.md`, PDFs in `content/Games/pdf/`). `content/.obsidian/` is the vault's editor config; its CSS snippet styles Obsidian only, not the published site.
- `quartz.config.yaml` — site config + plugin list (replaces v4's `quartz.config.ts`/`quartz.layout.ts`).
- `.github/workflows/deploy.yaml` — the fork's GitHub Pages deploy.

Keep fork changes in those places where possible so upstream merges stay clean.

## Branches and remotes

- `v5` is the live branch (deploys on push). `v4` is the old Quartz-v4 branch and still the GitHub default.
- `origin` = the fork; `upstream` = `jackyzha0/quartz`. `npx quartz sync` pulls from upstream and pushes to origin.

## Commands

Node ≥ 22 (`.node-version` pins 22.16.0).

```bash
npm ci                          # install
npx quartz plugin install       # fetch plugins into .quartz/plugins (also runs via `npm run prebuild`)
npx quartz build --serve        # build content/ to public/ and serve locally with live reload
npx quartz build                # production build to public/
npm run check                   # tsc --noEmit + prettier --check
npm run format                  # prettier --write
npm test                        # all tests (tsx --test)
npx tsx --test quartz/util/path.test.ts   # single test file
npm run docs                    # serve upstream's Quartz docs (docs/) locally
```

## Architecture (v5)

- **Config is YAML, plugins are packages.** `quartz.ts` just calls `loadQuartzConfig()`/`loadQuartzLayout()` from `quartz/plugins/loader/config-loader.ts`, which reads `quartz.config.yaml`, falling back to `quartz.config.default.yaml` (upstream's defaults — baseUrl `quartz.jzhao.xyz`) if it's missing. Never delete `quartz.config.yaml`.
- Nearly every feature (markdown flavors, explorer, search, graph, page types, emitters, etc.) is a `@quartz-community/*` npm package listed under `plugins:` with `enabled`, `options`, `order`, and for components a `layout` block (`position`, `priority`). Change site behavior by editing these entries rather than code in `quartz/`. Schema: `quartz/plugins/quartz-plugins.schema.json`.
- Plugins can also come from git; those are installed into `.quartz/plugins` by `quartz/plugins/loader/gitLoader.ts` / `install-plugins.ts`.
- Pipeline: transformers (markdown/HTML AST) → filters (drop pages, e.g. drafts/unlisted) → emitters (write HTML/assets to `public/`). Upstream's design notes are in `docs/advanced/architecture.md` and `docs/advanced/making plugins.md`.

## Fork-specific config decisions

- `baseUrl: mhgerov.github.io/collectanea-ludorum-chartarum` — it's a GitHub Pages *project* site, so the `@quartz-community/cname` emitter is **disabled** (it would write a CNAME of `mhgerov.github.io`).
- Visual theme is "Card Room" (green baize dark mode, parchment light mode, gilt accents), ported from the vault's Obsidian snippet. Colors are in `configuration.theme.colors`; ornaments and textures are in `quartz/styles/custom.scss`. Fonts are set in the `@quartz-community/quartz-fonts` plugin options, **not** `theme.typography`: that plugin overrides the `--*Font` CSS variables and loads the fonts itself (`theme.fontOrigin` is `local` to avoid a second download).
- `unlisted-pages` and `encrypted-pages` (frontmatter `password` field) are enabled.
- Upstream workflows (`ci.yaml`, `deploy-v5.yaml`, `build-preview.yaml`, …) are guarded with `if: github.repository == 'jackyzha0/quartz'` and don't run here; only `deploy.yaml` deploys this site.

## Content conventions

- Notes are written in Obsidian (wikilinks, frontmatter `title`). `content/` is in `.prettierignore` on purpose — prettier would rewrite Obsidian's tab-indented lists and spacing. Don't reformat notes.
- `ignorePatterns` skips `private`, `templates`, `.obsidian`.
