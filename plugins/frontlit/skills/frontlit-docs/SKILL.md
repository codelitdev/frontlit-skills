---
name: frontlit-docs
description: Write, edit, translate, or port documentation for FrontLit Docs in a Git repository. Use when the user wants to create, improve or translate FrontLit docs pages, or migrate an existing docs site (Fumadocs, Docusaurus, Mintlify, Nextra, GitBook, VitePress, plain Markdown/MDX), including an OpenAPI-generated API reference, into a FrontLit-connected docs folder and open a pull request.
---

# FrontLit Docs

FrontLit publishes docs from a folder of Markdown files (with a small set of MDX-style rich blocks) in a GitHub repository, plus an optional API reference generated from an OpenAPI spec. A merged pull request goes live automatically after FrontLit validates it. Your job is to produce files that pass that validation on the first try and read well.

Read these as needed:

- `references/format.md`: the exact file, frontmatter, Markdown, link, section and translation rules. **Read before writing any file.**
- `references/mcp.md`: current tools for source ownership, unsaved-document validation, Git check reports, connection and scopes. Read when using MCP or diagnosing a remote validation failure.
- `references/porting.md`: the conversion table for other docs frameworks, how to keep an older version of the docs alongside the new one, and how to diagnose a failed remote check. Read when porting or when the remote check fails.
- `references/writing.md`: how to write pages that work for readers, search and AI answers, and how to translate them.
- `references/from-code.md`: writing docs that don't exist yet from the product's source code: inventory, splitting the work, checking claims, reporting bugs. Read before documenting a product or feature from its code.

## Choose Git or MCP

Use repository files for Git-managed docs and `_sections.json`. Prefer connected FrontLit MCP for source discovery, live publication/check status and server validation; discover the actual tool names/schemas first. Installing a skill alone does not connect MCP.

`get_documentation_github` identifies the configured source; `get_documentation_settings` reports docs ownership. A pages-only Git connection does not make docs Git-managed. `validate_documentation` validates unsaved document content; it does not parse a repository YAML frontmatter block or validate the whole Git manifest. Read `references/mcp.md` for the input shape and diagnostics workflow.

MCP is optional for ordinary repository edits: use the bundled checker and PR validation when it is unavailable. Offer a FrontLit connection only when a requested live operation needs it. Website name/logo changes use `get_team_settings` / `update_team_settings` and the `frontlit-pages` branding guidance; changing a docs frontmatter title does not rename the website.

## 1. Find the docs folder

1. FrontLit syncs everything from one site folder (`frontlit/` by default, or the repository root); docs live in its `docs/` subfolder, e.g. `frontlit/docs/`, next to `pages/` and `site.json` (those are the frontlit-pages skill's). Look for that folder, or for `_sections.json` containing `"version": 1`; its folder is the docs folder.
2. If FrontLit MCP is connected, prefer `get_documentation_github`: inspect `binding.owner`, `repository`, `branch`, `root`, `directory` and `docsEnabled`. Use the docs folder only when docs sync is enabled; pages can be Git-managed independently.
3. If neither exists, ask the user which folder FrontLit is connected to. Do not guess, because only that folder is published.
4. If the repository is not connected yet, the user connects it in FrontLit (Settings → Integrations → GitHub). When the site folder is missing, the setup opens a pull request that creates it. Have the user merge that first, then branch from the result so the port's pull request gets FrontLit's check. An organization that isn't listed in the connect dialog must install the FrontLit GitHub App first ("Add an organization or account"); on GitHub, an organization owner installs it or approves the request.

## 2a. Writing or editing docs

1. Read the existing pages in the folder and `_sections.json` to match structure, tone and section names. If the pages don't exist yet and the code is the source, follow `references/from-code.md`: agree on the gap list with the user first, check every claim against the code, and report bugs you find instead of documenting them.
2. Write or edit `.md` files following `references/format.md` and `references/writing.md`.
3. Validate (step 3), then commit on a new branch and open a pull request against the connected branch.

## 2b. Porting an existing docs site

1. **Inventory.** Find the source docs (content folder, navigation config such as `meta.json`, `sidebars.js`, `mint.json`, `docs.json`, `_meta.json`, `SUMMARY.md`). Record every page with its current URL, title, description and nav position. Identify the framework and every custom component in use (`grep -ho "<[A-Z][A-Za-z]*" -r <content>` lists them).
2. **Plan.** Map navigation groups to sections (folders + `_sections.json`), and map each page to a target path and `slug`. Keep current URLs where possible: set `slug` to the old path relative to `/docs`. Note generated pages (API references from OpenAPI, changelogs built from code) that have no source file; skip them and report them. Note the old host (e.g. `docs.example.com`) and the path it served the docs under: the redirect plan in step 5 needs them.
3. **Convert** each page using `references/porting.md`; `scripts/port.mjs` does the mechanical part (frontmatter, navigation, admonitions, tabs and other components, links, redirects) and lists what needs a human. Then move images that aren't absolute https URLs with `scripts/images.mjs` ("Images" in `porting.md`). Change syntax only; keep the author's wording, examples and order. Keep supported rich blocks (Callout, Tabs, Steps, Cards, Accordions, CodeGroup, TypeTable, Button, WebPreview, H5P) as they are; rename `.mdx` to `.md`. Never invent content to replace a widget; link to it or state what was removed.
4. **API reference.** If the source generates one from OpenAPI, do not port its pages: point FrontLit at the committed spec instead (`references/porting.md`, "API reference"). Check the spec first with `scripts/openapi.mjs <spec> --mount=<url-path> --routes`: it reports what FrontLit would refuse and the gaps to fix before anyone relies on the reference (missing `operationId`s, authentication "Try it" can't send, CORS with `--cors-origin`). It publishes the whole spec, so tell the user.
5. **Plan the redirects; do not modify or delete the old docs site.** Old links must keep working. `scripts/redirects.mjs <port-redirects.json> --host=<old-host>` prints the redirect-domain setup (path prefix plus a rule per renamed page); put it in the pull request description, and check every target with `check.mjs --redirects=<map>`. Setting it up and retiring the old site happen after the user has checked the result, when asked: "Redirects and retiring the old site" in `references/porting.md`, in separate pull requests.
6. Validate (step 3), then open one pull request containing all pages and `_sections.json`.

## 2c. Translating docs

1. **Languages.** Read `defaultLocale` and `locales` from `_sections.json` (or from `site.json` when landing pages sync from the repository too; it then owns the list, and `_sections.json` must match it or leave it out). If the language the user wants isn't there, add it (supported: `en`, `fr`, `de`, `es`, `pt-BR`, `ja`, `zh-CN`); adding a language publishes its `/<code>/docs` area once merged, so confirm with the user first. Add section `labels` for it.
2. **Layout.** Keep the one in use: language folders (`fr/guides/inbox.md`) or suffixes (`guides/inbox.fr.md`). With no translations yet, use folders. See "Translations" in `references/format.md`.
3. **Worklist.** `check.mjs` lists each language's missing pages, and translations whose source file has a later commit ("outdated"). Translate the missing ones; for an outdated one, read what changed in the source since the translation was last committed (`git diff $(git log -1 --format=%H -- <translation>) -- <source>`) and update the matching sections.
4. **Translate** following "Translations" in `references/writing.md`: same structure, `{#id}` on every translated heading, code and identifiers untouched, no `nav_order`.
5. Validate (step 3), then open **one pull request per language**. Its description lists the pages translated, the pages updated, and the pages still missing.

If the docs are editor-owned (`get_documentation_settings` reports `source: "editor"`), translations are made in FrontLit, not in files: follow "Translate editor-owned docs" in `references/mcp.md`.

## 3. Validate before opening the pull request

- If connected FrontLit MCP exposes `validate_documentation`, use its unsaved-document mode for changed document bodies and fix the returned diagnostics; see `references/mcp.md`. This complements the file checker; it does not validate Git YAML frontmatter or the complete candidate manifest.
- Run the checker bundled with this skill (Node 18+, npm). It is `scripts/check.mjs` in the folder that contains this `SKILL.md`; run it from the repository root:

  ```bash
  node <path-to-this-skill>/scripts/check.mjs <docs-folder> [--api-mount=<url-path>] [--tree] [--redirects=<map.json>]
  ```

  It parses every page with FrontLit's own Markdown parser (the `@frontlit/text-editor` package the pull request check runs), which npm installs into a cache on the first run (about 100 MB; refreshed daily). So a page it accepts is a page FrontLit accepts, as of the latest published parser. Around that it checks what spans pages: sections, duplicate routes, broken internal links (to routes or `.md` files) and anchors, and translations (pairing, per-language routes, the anchor on the page a link lands on). With `locales` declared it ends with each language's missing and outdated translations. When the parser can't be installed (offline, no npm) it says so and falls back to built-in rules that catch only the common failures; `--no-parser` forces that mode, `--parser=<dir>` loads the package from another `node_modules` (a local FrontLit build).

  If the site has an API reference, pass its URL path (e.g. `--api-mount=api`). Links under `/docs/<url-path>/` are generated pages, so the checker skips them instead of reporting them as broken.

  `--redirects` checks that every `/docs/` target in a redirect map (`port-redirects.json`) is a public page and every `#anchor` a heading on it.

  `--tree` prints the sidebar FrontLit will build: sections in order, each section's pages by `nav_order` (deeper folders don't nest; a section is one flat list), drafts marked, and each page's route. Read it after a port or a reorganisation. Warnings (repeated labels in one section, a configured section without public pages) don't fail the run but are worth fixing. The closing line gives the number of public docs, which should match the count in the pull request check's summary.

  A diagnostic without a line number came from FrontLit's final structure check; the checker then lists lines its built-in rules suspect ("Possible cause"). The pull request check stays final: if it fails, read its annotations (and available MCP check reports), fix every reported issue and push to the same branch. Recheck the current PR head after the new remote result completes; a local pass alone does not establish remote success. See "Diagnosing a failed remote check" in `references/porting.md`.
- If the repository's CI formats or lints Markdown (Prettier, markdownlint), run it on the new files, then run the checker again, because formatters rewrite Markdown.

## 4. Pull request

- Branch name: `docs/<short-topic>`; target the connected publishing branch.
- Open it with `gh pr create` if the GitHub CLI is available; otherwise push the branch and give the user the GitHub compare link to open it.
- Title: what changed, e.g. `Port docs from Fumadocs to FrontLit` or `Add webhooks guide`.
- Description: pages added/changed, sections, anything skipped or simplified (generated pages, removed widgets, components that could not be kept), the API reference spec path and URL path if used, URLs that changed and the redirect plan for the old host, and any bugs found while writing (`references/from-code.md`).
- Remind the user that merging publishes the pages, and that `published: false` pages are merged but stay private drafts.
