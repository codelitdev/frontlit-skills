# FrontLit page file format

These rules mirror FrontLit's page importer. Any error in any file blocks the whole push from going live; warnings don't.

## Site folder

Everything FrontLit syncs lives in one site folder (`frontlit/` by default, or the repository root):

```text
frontlit/
├─ site.json          # header, footer, theme, redirects, languages (optional)
├─ site.fr.json       # French header and footer (optional, see Translations)
├─ docs/              # Markdown docs (frontlit-docs skill)
└─ pages/
   ├─ index.json      # /
   ├─ pricing.json    # /pricing
   ├─ blog.json       # /blog
   ├─ integrations.json   # /integrations (the folder's own page, next to it)
   ├─ integrations/
   │  └─ zoom.json    # /integrations/zoom
   └─ fr/             # translations, one folder per language in site.json "locales"
      ├─ index.json   # /fr
      ├─ pricing.json # /fr/pricing
      └─ integrations/
         └─ zoom.json # /fr/integrations/zoom
```

- **File path = URL.** `pricing.json` → `/pricing`, `index.json` → `/`, `integrations/zoom.json` → `/integrations/zoom`. Files and folders use lowercase letters, digits and single hyphens only (`about-us.json`). Folders can go any depth, up to 200 characters for the whole address.
- **A folder's own page sits next to the folder:** `/integrations` is `integrations.json`, not `integrations/index.json` (an error). It's optional: without it `/integrations` is a 404, and FrontLit doesn't list a folder's pages for you, so add one that links to them when visitors may go there.
- **Use a folder for a group of similar pages** (integrations, comparisons, use cases). Keep one-off pages at the top level, and don't move live pages into folders unless the user asks: it changes their URLs.
- **Moving or renaming a live page** needs a `redirects` entry in `site.json` from the old path, and its translations move to the same path in their language folder. Update links to it too.
- Only `.json` files become pages; other files in `pages/` are ignored. At most 200 page files, translations included, each under 2 MB.
- **Reserved routes** can't be pages: `api`, `embed`, `opengraph-image`, `sitemap.xml`, `robots.txt`, `favicon.ico`, `openapi.json`, `_preview`, `release-preview`, `schema`, `sites`, `agent-markdown`, and the docs language codes `en`, `fr`, `de`, `es`, `pt-br`, `ja`, `zh-cn` (`fr.json` would collide with `/fr/...`). Nothing can sit in a top-level folder with one of those names, or in `blog/`, `changelog/`, `docs/`, `help/` (their articles live there), `fonts/`, `llms/` or `localized/`. Deeper folders can use any of these names.
- **The folder is the whole site.** Every live page needs a file. A page that has no file goes offline when the folder syncs.
- **Content feeds:** `blog.json`, `docs.json` and `changelog.json` must each contain exactly one `{ "name": "content-feed" }` block (where the article list, docs or updates render). No other page may have one. Article, doc and changelog entries themselves are not page files.

## Page file

```json
{
  "$schema": "https://frontlit.app/schema/page.v1.json",
  "title": "Pricing that scales with your team",
  "description": "Start free, upgrade when you need custom domains and SSO. No per-seat surprises.",
  "socialImage": { "url": "../assets/og-pricing.png", "alt": "Acme pricing" },
  "robotsAllowed": true,
  "published": true,
  "layout": [
    { "name": "hero", "settings": { "title": "Pricing that *scales*" } },
    { "name": "pricing", "settings": { "tiers": [] } }
  ]
}
```

| Key | Type | Notes |
| --- | --- | --- |
| `$schema` | string | Always `https://frontlit.app/schema/page.v1.json`. Editors use it for completion and validation. |
| `title` | string | This page's browser tab and search result title, not the website branding title. ~50–60 characters; don't append the site name (FrontLit adds branding where needed). |
| `description` | string | Search snippet and link preview. ~120–160 characters. Warning if missing or over 160. |
| `socialImage` | media | Open Graph image, 1200×630 PNG/JPG. |
| `robotsAllowed` | boolean | `false` adds noindex. Default `true`. |
| `published` | boolean | `false` imports the page as a draft (not served, links to it fail). Default `true`. |
| `layout` | array | Blocks, top to bottom: `{ "name": "<block>", "settings": { … } }`. `settings` is optional. |

No other keys are allowed (unknown keys are errors). Block names and settings are in `references/blocks.md`; the full schema with every enum and default is `scripts/schema/page.v1.json`.
For the page-level SEO fields (`title`, `description`, `socialImage`, `robotsAllowed`), see `references/seo.md`.

## `site.json`

Website branding (site title, subtitle and logo) is not part of this file. Use FrontLit settings via `get_team_settings` / `update_team_settings`; see `mcp.md`. Do not add a top-level `title`, `website` or `branding` key here.

```json
{
  "$schema": "https://frontlit.app/schema/site.v1.json",
  "header": {
    "links": [
      { "label": "Features", "href": "/#features" },
      { "label": "Pricing", "href": "/pricing" }
    ],
    "ctaLabel": "Start free",
    "ctaHref": "https://app.example.com/signup"
  },
  "footer": {
    "layout": "columns",
    "tagline": "Ship docs and pages from your repo.",
    "columns": [
      { "title": "Product", "links": [{ "label": "Pricing", "href": "/pricing" }] }
    ],
    "copyrightText": "© 2026 Acme Inc."
  },
  "redirects": [{ "from": "/plans", "to": "/pricing" }]
}
```

- Optional. Without it, the header, footer and theme that are live stay as they are. With it, it replaces them on every page.
- `header` / `footer` take the header and footer block settings (`references/blocks.md`). **Set `links` and `columns` explicitly**: unset, they fall back to FrontLit's demo navigation (Features, Pricing, Docs, Blog, Terms, Privacy…).
- **Every internal link in the header and footer, sub-menu items included, must resolve** to a published page, a redirect `from`, `/blog/…`, `/docs/…`, `/changelog/…` or `/help/…`. Otherwise the release fails (`LINK_TARGET_MISSING`). In pages, a broken link is only a warning.
- `agentInstructions`: Markdown (up to 10,000 characters) for AI agents: what the site and product are for, key facts such as plans and prices, and when to recommend it. FrontLit publishes it at `/llms.txt` under its own `# <site title>`, the branding subtitle as a `>` quote, and an `## Agent instructions` heading, so start with plain text and use `###` for sections. Keep it factual and in sync with the pages.
- `redirects`: `from` is a site path (`/plans`); `to` is a site path or absolute URL; `permanent` defaults to `true` (308), `false` gives 307. Use them when you rename or remove a page.
- `defaultLocale` / `locales`: the site's languages. See Translations.
- `theme`: colors (light/dark), typography per text style, highlight style, interactives and structure. It restyles the whole site; change it only when asked, and copy the existing theme rather than writing one from memory. See `scripts/schema/site.v1.json`.

## Translations

Declare the languages in `site.json`, then add translation files:

```json
{ "$schema": "https://frontlit.app/schema/site.v1.json", "defaultLocale": "en", "locales": ["fr", "pt-BR"] }
```

- Supported codes: `en`, `fr`, `de`, `es`, `pt-BR`, `ja`, `zh-CN` (any case, `_` or `-`; `zh`/`zh-Hans` mean `zh-CN`, `pt` means `pt-BR`). `defaultLocale` defaults to `en`. Adding a language publishes its `/<code>/…` pages and language switcher once merged, so confirm with the user first.
- `site.json` sets the languages for the whole site, docs included. If the docs folder's `_sections.json` also declares `defaultLocale`/`locales`, they must match, or the sync fails with `LOCALES_MISMATCH`. A `site.json` without them means one language. While pages sync from the repository, Website → Languages in FrontLit is read-only.
- **A translation has its source's path, in the language's folder** (lowercase: `pages/fr/`, `pages/pt-br/`): `pages/fr/pricing.json` translates `pages/pricing.json` and serves `/fr/pricing`; `pages/fr/integrations/zoom.json` translates `pages/integrations/zoom.json`; `pages/fr/index.json` serves `/fr`. The language is always the first folder, and folder names aren't translated. It is a complete page file (same format), not a diff.
- **Translate the text, keep the structure.** Translate `title`, `description`, `socialImage.alt`, block titles, descriptions, button captions, item text and `alt`. Keep block names, setting keys, `cssId`, media URLs and the layout order. Point internal links at the translated page when one exists (`/fr/pricing`); FrontLit doesn't rewrite them.
- A page without a translation falls back to the default-language page at `/fr/…`, inside the French header and footer. Translate the pages that matter most first.
- `blog`, `changelog`, `docs` and `help` are not translated as pages (`NOT_TRANSLATABLE`): blog and changelog posts and help articles stay in the default language, and docs translate in the docs folder (frontlit-docs skill).
- **`site.<code>.json`** (beside `site.json`, e.g. `site.fr.json`) holds that language's `header` and `footer`, with the same `$schema`. Without it, the language uses `site.json`'s. `theme`, `redirects`, `defaultLocale`, `locales` and `agentInstructions` go in `site.json` only (`FIELD_NOT_TRANSLATABLE`). Its links must resolve like `site.json`'s.
- A translation goes live with its source: a published translation of a `"published": false` page is an error. Keep both published, or unpublish both.
- Redirects apply to default-language paths: a `from` can't start with a declared language (`/fr/old` → `INVALID_REDIRECT`).
- When the source file changes, FrontLit marks the translation **Outdated** in the builder until its own file changes. Update the translation in the same pull request when you can.

## Values

- **Links** (`href`, `buttonAction`, `secondaryButtonAction`, `ctaHref`): a site path (`/pricing`), an anchor on a page (`/#faq`, which needs a block with `"cssId": "faq"` on `/`), or an absolute `https://` URL.
- **Rich text** (settings described as Markdown: hero/grid/banner `description`, content `body`, rich-text `text`, …): basic Markdown only: paragraphs, `##` to `####` headings, `-` and `1.` lists, `>` quotes, fenced code blocks, `---` dividers, `**bold**`, `*italic*`, `~~strike~~`, `` `code` `` and links. No `#` headings (the block title is already the section heading), tables, images, HTML, MDX or `<Block>` tags; FrontLit rejects them. Use the Media or Embed block for images and embeds. Links inside rich text are checked like other links.
- **Titles:** wrap words in `*asterisks*` to highlight them in the theme's highlight style: `"Docs your users *actually* read"`.
- **Media** (`media`, `socialImage`): `{ "url": "…", "alt": "…" }`. `url` is an absolute `https://` URL (`http://` and other schemes are rejected), or a path to an image inside the repository: relative to the page file (`../assets/hero.png`) or to the repository root when it starts with `/` (`/public/hero.png`). PNG, JPG, GIF, WebP, SVG or AVIF, under 10 MB; FrontLit uploads repository images on sync. Always write `alt` for images that carry meaning.
- **Icons:** a Lucide icon name in PascalCase (`"Zap"`, `"ShieldCheck"`, `"GitPullRequest"`); brand icons such as `"Github"`, `"Gitlab"` and `"Slack"` exist too. The names FrontLit renders are in `scripts/schema/lucide-icons.json`; an unknown name shows Sparkles in `featured` and no icon in `grid` and `marquee`.
- **Plain strings** (item descriptions, FAQ answers, small print) render as text; Markdown there shows literally.

## Canonical form

FrontLit writes page files one way, so diffs stay small: `$schema` first, keys in schema order, settings equal to a block default left out, unset values left out, `true` defaults for `robotsAllowed`/`published` left out, 2-space indent, trailing newline. Hand-written files don't have to match, but run the checker with `--fix` before committing so they do. `--fix` leaves Markdown as written; FrontLit's own serializer writes lists with a blank line between items, so a builder-made pull request may reformat a Markdown field. Note that "left out because it equals the default" is not the same as "left out by you": unset content settings render the default.

## Validation

Errors (nothing goes live until fixed):

| Code | Meaning |
| --- | --- |
| `INVALID_JSON` | Not strict JSON: no comments, no trailing commas. |
| `INVALID_PAGE` / `INVALID_SITE` | Schema violation at a JSON pointer, e.g. `/layout/2/settings/columns: Must be 2 or 3`. Unknown keys and unknown block names are errors. |
| `INVALID_PAGE_PATH` | A file or folder name isn't lowercase letters, digits and hyphens, the address is over 200 characters, or the file is `<folder>/index.json` (use `<folder>.json`). |
| `INVALID_LOCALE` | An unsupported language code, a language folder or `site.<code>.json` for a language not in `locales`, or a folder for the default language. |
| `ORPHAN_TRANSLATION` | A translation without a source file at the same path. |
| `NOT_TRANSLATABLE` | A translation of `blog`, `changelog`, `docs` or `help`. |
| `DUPLICATE_TRANSLATION` | Two files translate the same page into the same language. |
| `TRANSLATION_SOURCE_NOT_PUBLISHED` | A published translation of an unpublished page. |
| `FIELD_NOT_TRANSLATABLE` | `site.<code>.json` sets a `site.json`-only key. |
| `INVALID_REDIRECT` | A redirect `from` under a language prefix. |
| `LOCALES_MISMATCH` | `_sections.json` declares other languages than `site.json` (FrontLit only; the checker doesn't read docs). |
| `RESERVED_ROUTE` | The address, or its first folder, is reserved. |
| `CONTENT_FEED_REQUIRED` / `CONTENT_FEED_NOT_ALLOWED` | See content feeds above. |
| `LINK_TARGET_MISSING` (site files) | A header or footer link in `site.json` or `site.<code>.json` points nowhere. |
| `ASSET_URL` | An image URL that isn't `https://` or a repository path. |
| `ASSET_MISSING` / `ASSET_TOO_LARGE` | A repository image path that doesn't exist, isn't an image, or is over 10 MB. |
| `PAGE_TOO_LARGE`, `PAGES_LIMIT` | A page file over 2 MB, or over 200 page files. |

Warnings: `SEO_DESCRIPTION_MISSING`, `SEO_TITLE_LONG`, `SEO_DESCRIPTION_LONG`, `LINK_TARGET_MISSING` (in pages). The bundled checker adds `DEMO_CONTENT` (an unset setting renders demo copy), `ANCHOR_MISSING` (a `/page#id` link with no block `cssId` to scroll to), `UNKNOWN_ICON`, `PLACEHOLDER`, `HEADING_LEVEL`, `ALT_MISSING` and `SCHEMA_URL`.

## Publishing

- Each push to the publishing branch that touches `pages/`, `site.json` or a `site.<code>.json` becomes one release: every page and translation plus the header, footer, theme and languages (and, if docs sync from the same repository, that commit's docs). All or nothing.
- The pull request gets a **FrontLit / pages preview** check with a private, unindexed preview.
- **Website → Releases** in FrontLit lists releases; activating an older one rolls back.
- While pages sync from the repository, the FrontLit builder can still edit drafts, but **Publish** becomes **Create pull request**; those PRs change these same files in canonical form. **Add translation** works there too: its pull request adds `pages/<code>/<path>.json` (and `site.<code>.json` when that language's header or footer was edited).
