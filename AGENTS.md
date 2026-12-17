# Orstrax agent rules

MUST: Before changing this project, read the canonical Orstrax standards in this repository:

- `./ORSTRAX_ENGINEERING_AND_PRODUCT_STANDARDS.md`
- https://github.com/orstrax/orstrax-ui/blob/main/ORSTRAX_ENGINEERING_AND_PRODUCT_STANDARDS.md

This repo **is** the source of truth for hosted theme, family X, wordmark, mark, and cross-product standards.

Highest-risk rules:

- Orstrax-branded apps consume hosted CSS from this origin. Do not tell apps to copy CSS locally.
- Production apps pin a **versioned** theme URL. `/theme/current/` is not the production pin.
- Independent brands MUST NOT load this theme.
- Changing `public/assets/orstrax-x.png`, `orstrax-wordmark.png`, or a promoted theme version requires updating the canonical standards if paths/versions change.
- Product lockup is `[hosted X] + [product name]`. Do not typeset the X or put “Orstrax” beside it.
- New cross-product conventions MUST be written into `ORSTRAX_ENGINEERING_AND_PRODUCT_STANDARDS.md`, not only into consumer apps.


## Desk documentation

Orstrax Desk is the content system for Help articles and changelogs. Routine documentation updates must use its API. Never edit, commit, or deploy the Orstrax Desk repository solely to update help articles, changelogs, release notes, or other managed content.

Use `DESK_API_KEY` for this product's help center only, from the Desk repo:

```
npm run desk:content -- whoami
npm run desk:content -- articles search "topic"
npm run desk:content -- articles upsert --slug article-slug --title "Title" --category category-slug --html-file ./article.html --publish
npm run desk:content -- changelog upsert --title "Release title" --summary "Summary" --item "Change::What changed"
```

1. Search for existing documentation before creating an article.
2. Update documentation through the API.
3. Verify `whoami` is the correct tenant and the command succeeded.
4. Report which documentation was updated.
5. Do not trigger a Desk deployment.

If API access is unavailable, report the blocker. Do not silently edit `orstrax-desk` content files, bump `SEED_VERSION`, or commit that repository.

## Project addendum

```
PROJECT:              orstrax-ui (@orstrax/ui)
PRODUCT:              Orstrax UI (runtime theme + optional React primitives)
PRODUCTION URL:       https://ui.orstrax.io
HELP CENTER:          https://desk.orstrax.io/help (Desk product; this repo is not a Help Center)
BRAND TYPE:           orstrax-branded (shared infrastructure)
SHARED UI:            this repo hosts it; pinned consumer version v1.0.9
EMAIL:                none
DEPLOYMENT:           Vercel project orstrax-ui
IMPORTANT INTEGRATIONS: none (static theme/assets)
PROJECT-SPECIFIC EXCEPTIONS:
  - Not a Next.js app; no Next.js AGENTS block.
  - Optional npm package is secondary to the hosted CSS/assets.
```
