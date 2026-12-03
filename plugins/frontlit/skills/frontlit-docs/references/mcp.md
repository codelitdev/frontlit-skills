# FrontLit MCP for Git documentation

Discover available tools and inspect their current schemas; clients may prefix their names. MCP assists the Git workflow with live state and validation. It does not replace the repository source or authorize publication by itself.

## Source and publishing state

- `get_documentation_github({})` returns the source connection. Read `binding.owner`, `repository`, `branch`, `root` (site folder), `directory` (docs folder), `docsEnabled` and `pagesDirectory`. A configured pages-only connection is not a docs Git connection.
- `get_documentation_settings({})` returns docs `source` (`editor` or `git`), draft version and active publication ID. If docs are editor-owned, do not describe a file edit as synced or live. Configure the requested Git workflow through the dashboard; connecting MCP alone does not enable Git sync.
- `get_documentation_github` exposes `binding.observedSha`, `validatedSha` and `liveSha`. A push, a validation pass and a live publication are different outcomes; report only the state confirmed by the result.

Do not change ownership, pause sync, grant capabilities or connect/disconnect a repository just to bypass a write failure. Some setup/activation tools require the original account's interactive browser consent and cannot finalize through MCP; follow their returned action instead of repeatedly retrying.

## Edit an editor-owned page

When docs are editor-owned (`source: "editor"`), the pages live in FrontLit, not in files. Find the page with `list_documentation_pages`, read it with `get_documentation_page` (its `draftMarkdown` is the body in this skill's Markdown format, also returned verbatim as its own text block), and change it with `edit_documentation_page`:

```json
{"documentId": "doc_…", "edits": [{"old_str": "Run the instaler.", "new_str": "Run the installer."}]}
```

Edits are exact replacements on `draftMarkdown`, applied in order, all or nothing; each `old_str` must match exactly once. `EDIT_NOT_FOUND` or `EDIT_AMBIGUOUS` means read again or add surrounding text; diagnostics with line numbers mean the edited Markdown is invalid and nothing was saved; `STALE_DOCS_DRAFT` means someone saved at the same moment, so read again and retry. It writes the draft only: publish with `publish_documentation_page` when the user asks. Use `update_documentation_page` (with `expectedDraftVersion`) for title, slug or section changes and full rewrites, not for small body changes.

## Translate editor-owned docs

When docs are editor-owned, translations are pages too. The team's languages are `locales` in `get_documentation_settings`; changing them (`update_documentation_settings`) changes the public site, so only do it when the user asks.

1. `list_documentation_pages({"needsTranslation": "fr"})` lists default-language pages whose French translation is missing or outdated; each listed page carries its existing translations and their state.
2. Read the source with `get_documentation_page`.
3. Missing: `create_documentation_page` with `translationOf` (the source `documentId`), `locale`, the translated `title`, `excerpt` and `markdown`. Don't set section or order (they come from the source); set `slug` only for a localized URL. `TRANSLATION_EXISTS` names the translation that already exists.
4. Outdated: read the translation too (`list_documentation_pages({"locale": "fr"})` lists the language's pages), bring it in line with the source (`edit_documentation_page` for a few sections, `update_documentation_page` with `markdown` for a rewrite), then `update_documentation_page` with `markCurrent: true` and its current `expectedDraftVersion`. Set `markCurrent` only once the whole page matches the source.
5. Publish every draft in one `publish_documentation_changes`, and only when the user asks: a translation goes live only with its source page published.

Keep each source heading's anchor with `{#id}` on the translated heading and follow `writing.md`, "Translations". `TRANSLATION_FIELD_OWNED_BY_SOURCE` means the field (section, order) belongs to the source page.

## API reference (OpenAPI)

The API reference is configured on the Git connection, separate from the docs folder. Discover the exact tool names and schemas first (they mirror the REST operations `getApiReference`, `previewApiReference`, `updateApiReference`).

- Get status: the saved spec path and URL path, the live reference, and the latest failed import with diagnostics (`OPENAPI_NOT_FOUND`, `OPENAPI_PARSE`, `OPENAPI_INVALID`, `OPENAPI_UNSUPPORTED`, `OPENAPI_LIMIT`, `OPENAPI_DUPLICATE_OPERATION`, `ROUTE_COLLISION`).
- Preview: dry-runs the import on the connected branch's head, so the spec must already be committed and pushed there. It reports the operation pages that would publish and any problems. Use it before saving. To check a spec before it is pushed, run `scripts/openapi.mjs` locally (`porting.md`, "API reference").
- Update: saves the spec path and URL path and syncs immediately; a null spec path unpublishes the API reference. This changes the live site and makes the whole spec public, so only call it when the user asked for it.

## Redirect domains

`add_redirect_domain` (hostname, `pathPrefix`), `update_redirect_domain` (`pathPrefix`, `rules`), `verify_redirect_domain` and `remove_redirect_domain` manage an old host that redirects to the site; `get_domain_settings` lists the current ones with the DNS records to create. `scripts/redirects.mjs --json` prints the prefix and rules for a port. Adding or changing one affects live traffic once DNS points at FrontLit, so only call them when the user asked; the DNS records are the user's to create.

## Validate unsaved content

The current tool is `validate_documentation`. Its argument is an `input` object. To validate a proposed document without saving it:

```json
{
  "input": {
    "mode": "document",
    "draft": {
      "title": "Stretch pizza dough",
      "excerpt": "Shape an airy pizza crust by hand.",
      "slug": "pizza-making/stretching",
      "markdown": "Start with rested dough.\n\n## Stretch gently\n\nSupport the dough as you turn it."
    }
  }
}
```

Map frontmatter `description` to `draft.excerpt`; pass the actual Markdown body separately from YAML. Use the resolved slug, not the `.md` filename. The tool validates content against the team's current publication, so new sibling documents or anchors may be absent there. Per-document diagnostics are not a whole-PR manifest verdict. Do not delete correct links merely because unpublished siblings are missing from current live state.

Check `publishable` and diagnostics including `blocksSave` / `blocksPublish`. A successful transport response alone is not a validation pass. Run the bundled file checker for frontmatter and cross-file links; the Git check on the candidate commit remains authoritative. `validate_documentation` publication mode uses saved document IDs and expected versions; do not save drafts just to validate repository files.

`validate_documentation_github_source` can preflight an immutable Git snapshot during an existing authorized GitHub setup workflow. It requires real `setupId`, `installationId`, `repositoryId`, `branch` and site `root`; inspect the schema and use returned setup values. Do not invent IDs or start/reconfigure an integration merely to replace a PR check.

## Diagnose a failed Git check

1. Resolve the PR's current head SHA; a newer user commit may have replaced the head previously checked.
2. Use `list_documentation_github_checks` and `get_documentation_github_check` for FrontLit's docs check status. Diagnostic text may be redacted; retrieve available GitHub check annotations for file/line details when needed.
3. Fix the reported cause and check the rest of the changed files for the same issue; `check.mjs` reports every broken page at once with the same parser. Older FrontLit versions stop at the first broken page.
4. After pushing, wait for the new head's docs validation result. If it has not appeared or completed, say it is pending; a passing pages preview is not a passing docs check.

## Connect only when needed

Git authoring and the local checker work without MCP. For a requested live-state operation that needs missing tools, offer to connect FrontLit or use the equivalent dashboard view. Discover existing connections first so a plugin-provided server is not duplicated.

Endpoint: **`https://api.frontlit.app/mcp`**, Streamable HTTP with OAuth discovery. Sign in and select the intended FrontLit team. Documentation reads and validation require `documentation:read`; Git setup/preflight may require additional management permissions exposed by the server. Do not request unrelated write scopes for read-only checks.

- **Claude Code plugin installation:** the plugin bundles `.mcp.json`. Use `/mcp` to authenticate it.
- **Standalone skill in Claude Code:** offer `claude mcp add --transport http frontlit https://api.frontlit.app/mcp`, then `/mcp` to authenticate.
- **Standalone skill in Codex:** offer `codex mcp add frontlit --url https://api.frontlit.app/mcp`, then `codex mcp login frontlit` with the required scopes when requested.
- **Other clients:** add the endpoint in remote MCP settings and complete OAuth.

The user still needs to authenticate and approve access. No secrets belong in the skill or plugin. A missing scope or denied connection leaves the affected live operation pending; continue independent repository work.

Source contract: FrontLit `apps/api/src/mcp/tools/documentation.ts`, `documentation-github.ts`, `mcp/policy.ts`, and `packages/api-contract/src/schemas/documentation.ts` / `documentation-github.ts`. Recheck these when the MCP contract changes.
