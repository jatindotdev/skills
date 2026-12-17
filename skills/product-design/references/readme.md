# README as the front door

For many people the README is the product page. Design it like one. It follows the same rules as a page: one idea, proof beside the claim, install first.

## Shape

1. **Centered header:** the icon (a real tile at about 128 px), the name, one pitch line, a short row of badges only if each earns its place (release, licence, CI), and links (site, releases).
2. **Install, immediately.** The one command, copyable, with the platform need under it. Two methods at most; recommend one.
3. **A real capture** of the product: a terminal recording or screenshot that shows what it does. Not a mock. Label an example as an example.
4. **Why, in a few lines.** What problem, in plain words. Not a feature list.
5. **A short usage** with the three or four commands people use first, each with its real output.
6. **Numbers**, if any, from the one measured table (method beside each number).
7. **Honest limits:** what it does not do, what is untested, platform gaps.
8. **Licence and contributing** at the end.

Keep it a few screens. Move depth to `docs/` and link it.

## Rules

- **One source of truth.** The measured table, the install command and the feature claims live in one place and every other surface quotes them. When they change, grep the README, page, posts, release notes and store text.
- **Terminal captures must work in light and dark.** Do not paste a screenshot with a black or white background that vanishes in the other mode. Use a transparent or neutral-ground capture, an SVG with its own ground, or a `<picture>` with `prefers-color-scheme` sources. Test both GitHub themes.
- **The header image works in both modes** too, for the same reason.
- **No claims without evidence:** no "blazing fast", no "private by design" unless measured and checked.
- **Copy rules apply:** short, sentence case, no em dashes, numbers over adjectives.
- **Links on their own line**, never a period after a URL.
- **Keep the install section in step with the page and the install script.** Changing one means checking the others.

## Check

Read the first screen on GitHub in light and dark, on a phone width. The name, the one line, the install command and a real picture of the product are visible without scrolling more than one screen. Every number has its method.
