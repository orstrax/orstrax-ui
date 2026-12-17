# Orstrax agent rules

MUST: Before changing this project, read the canonical Orstrax standards:

- https://github.com/orstrax/orstrax-ui/blob/main/ORSTRAX_ENGINEERING_AND_PRODUCT_STANDARDS.md
- Local sibling (if present): `../orstrax-ui/ORSTRAX_ENGINEERING_AND_PRODUCT_STANDARDS.md`

Keep this file short. Product exceptions belong in the addendum below, not as a second copy of the standard.

Highest-risk rules:

- Orstrax-branded products MUST load hosted `ui.orstrax.io` CSS. MUST NOT copy or fork the theme.
- MUST use the hosted family X + product name. Lockup = `[X] Orderflow` (or Desk / Admin). MUST NOT recreate the X locally.
- Independent brands (Ecloras, Financial Fern, Sunday Maker) MUST NOT load the Orstrax theme.
- Customer Help belongs in Orstrax Desk. Feature work is not done until Help/Resources/marketing impact is checked.
- MUST use Resend for application email unless this addendum documents an approved exception.
- Public claims MUST match verified product behavior.
- Customer-facing copy MUST NOT expose engineering internals.

<!-- If this is a Next.js app, keep the nextjs-agent-rules block that `next dev` manages. -->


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
PROJECT:
PRODUCT:
PRODUCTION URL:
HELP CENTER:
BRAND TYPE:           orstrax-branded | independent | company-site
SHARED UI:
EMAIL:
DEPLOYMENT:
IMPORTANT INTEGRATIONS:
PROJECT-SPECIFIC EXCEPTIONS:
```
