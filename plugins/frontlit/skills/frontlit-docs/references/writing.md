# Writing FrontLit docs that work

FrontLit pages are read by people, found through search, and split into chunks by heading to answer questions in the site's AI assistant. The same habits serve all three.

## Pages

- **One task or concept per page.** "Upload a file" and "Configure storage" are two pages, not one.
- **Title says what the page does,** in sentence case: "Upload files from React", not "React Integration Guide".
- **Description:** one sentence on who it's for and what they'll be able to do. It's the search snippet.
- **First paragraph answers the question** the title raises. Prerequisites go right after, as a short list.

## Headings

- Use `##` for main parts and `###` below them. Don't skip levels.
- Make each heading meaningful on its own ("Set the API key", not "Step 2" or "Next"). Answers cite sections by heading, and headings become link anchors.
- Keep each section self-contained: restate the subject instead of "it" or "as above", because a section may be shown without the rest of the page.

## Content

- Lead with the action, then explain. Short paragraphs, one idea each.
- Every code block should run as written. Show expected output when it helps.
- Name things exactly as they appear in the product UI, CLI and API.
- Put warnings right before the step they apply to, as a `<Callout type="warning">` (or `> **Warning:** …` for plain Markdown).
- Use `<Steps>` for sequences, `<Tabs>` for alternatives the reader picks between (languages, frameworks) and `<CodeGroup>` for the same code in several package managers. Don't use them for layout. Use `<Button>` for the one next action on a page (not for every link), and `<WebPreview>` to point to an outside page worth a visual card.
- Prefer tables for options and parameters; lists for sequences.
- Link to the page that explains a concept instead of re-explaining it.

## Translations

- Translate prose, titles, descriptions, `nav_title`, image `alt` text, and `title` props on `<Callout>`, `<Card>`, `<Accordion>` and `<Tabs>` items.
- Never translate code, identifiers, CLI flags, URLs, frontmatter keys, or component names and props other than those titles. A `<Tab value>` must keep matching its `items`.
- Name UI elements as the product shows them in that language, if it is localized; otherwise keep the English labels, so readers find them on screen.
- Keep the source's block structure and heading order, so citations and anchors line up across languages.
- Keep every source heading's anchor: `## Configurer l'e-mail {#set-up-email}`. Without `{#id}`, translating the heading changes the anchor and links into the page break.
- Leave internal links as they are; FrontLit sends readers to the page in their language when it exists.
- Don't add `nav_order`; a translation sorts with its source.

## Before opening the pull request

- Titles, descriptions and slugs are set; slugs match existing URLs when replacing pages.
- Every internal link and anchor resolves.
- No placeholder text, TODOs or invented API details.
- New pages have a `nav_order` that places them sensibly in their section (translations don't).
