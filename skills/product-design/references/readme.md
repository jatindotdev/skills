# README as the front door

For many people the README is the product page. Design it like one: one idea, proof beside the claim, install first. Then stop. A README that also tries to be the manual is hard to read as either.

## Shape

Aim for about 60 lines once the product has a site with docs.

1. **Centered header:** the icon (about 112 px, linked to the site), the name, one pitch line, one line of what it is, and three links: Website, Docs, Releases. Badges only if one changes a reader's decision. Usually none do.
2. **A real capture** of the product: a terminal recording or screenshot that shows what it does. Not a mock.
3. **Install.** The one recommended command. Other methods are a link to the docs.
4. **Use.** The three or four commands people run first, then at most three short points on what makes it different.
5. **A link to the docs** for every command, error and limit.
6. **Build from source and licence** in two or three lines.

No collapsed sections, no FAQ, no tables of every command, no speed tables. Those go in the docs (`docs.md`). A product without a site keeps its depth in `docs/` and links that.

## Moving depth out

- Move first, then cut. Check that each fact removed is in the docs, and that the docs are live, before the short README ships.
- Search for links to the README's old headings and for images nothing uses any more.

## Rules

- **One source of truth.** The measured table, the install command and the feature claims live in one place and every other surface quotes them. When they change, grep the README, docs, page, posts, release notes and store text.
- **Captures and the header image must work in light and dark.** Use a neutral ground, an SVG with its own ground, or a `<picture>` with `prefers-color-scheme` sources. Test both GitHub themes.
- **No claims without evidence:** no "blazing fast", no "private by design" unless measured and checked.
- **Copy rules apply:** short, sentence case, no em dashes, numbers over adjectives.
- **Never a period after a URL.**

## Check

Read the first screen on GitHub in light and dark, on a phone width. The name, the one line and a real picture are visible at once, and install is next. Then scroll: if anything would be looked up rather than read, it belongs in the docs.
