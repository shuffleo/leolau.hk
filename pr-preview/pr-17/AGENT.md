# Agent notes

## Mixed HTML + Markdown

Some content intentionally mixes raw HTML inside Markdown (e.g. `works/content.md` table rows that use `<a … data-preview="…">` for external hover previews).

- Treat that mix as intentional, not as messy markup to clean up.
- Do **not** rewrite HTML anchors into “cleaner” Markdown links, or otherwise normalize mixed HTML/Markdown, without asking first.
- When editing nearby text, leave the HTML attributes and structure intact unless the user explicitly asks to change them.

## Work pages: media before text

On a work's `content.md`, images and embeds come before the written explanation.

- After the `---` separator, place stills first, then video or audio embeds, then the description paragraphs.
- Do not move images or embeds back below the text, including when revising copy.
- New work pages follow this order.
