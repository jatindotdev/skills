# Documentation

Docs live on the product's own site, in the page's design. The README and the page link to them.

## One source

- Write one Markdown file. Build the page from it, and serve the Markdown itself beside it (`/docs` and `/docs.md`), so agents can read it without the page around it.
- The behaviour, the docs and the release change in the same piece of work. Docs describe the released version.
- A test checks that every in-page link lands, including links from the product page into the docs.

## Shape

- **One page while it fits.** Find in page works, and there is one place to look. Split only when a section has its own audience.
- **Order by need:** install, quickstart, commands, reading the output, errors, how it works, speed, limits, questions.
- **A heading per command,** with the exact syntax as the heading, so each one can be linked. Group them by what the reader is doing (open, act, read, debug), not alphabetically.
- **Tables only for short cells,** such as error codes.
- **Limits are stated plainly** and are easy to find.
- Real output in the examples, from the released version.

## Layout

- Contents on the left, pinned, with the current section marked. Text column about 70 characters.
- On a phone the contents fold into one row under the header, closed by default, and close again after a choice.
- The contents list scrolls itself to the current section. It never moves the page.
- Commands get a copy button. Reserve its column so long lines scroll beneath it. Output blocks don't need one.
- Inline code doesn't break in the middle on wide screens. On a phone it may.
- The common install command fits on one line at 390 wide.
- It works without a script: contents open, code selectable.
