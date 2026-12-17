# Product and landing pages

Read before drafting a page. Goal: someone lands, understands what the product means, trusts it, and does the one action.

## The signature idea

Every page has one object that is the product's meaning. Pick it before layout.

| Product kind | Signature object | What it proves |
|---|---|---|
| Speed or size claim | A measured card on the product picture, with method and a replay | The number and how it was got |
| Behaviour or feel | A small live piece of the real thing the visitor can operate | It works that way |
| CLI or API | A command, its real output, and the scene it causes | What it does, no GUI needed |
| Relationship (two actors, one resource) | Two actors and the refusal message the second one gets | The rule, shown |
| Compact or readable output | The raw output tied to the thing it describes, line by line | You can check the mapping |

Rules:
- The page's meaning is one object, not a list. Sections that do not support it go.
- The icon can be the object when it echoes the product's one behaviour (a badge seating in a notch for "one driver at a time"). Do not animate the icon in the hero; let the demo move it.
- A product with no GUI has no screenshot that explains it. A terminal block with real output is the picture.
- Keep a static state that tells the same story, so it reads on a phone, with Reduce Motion, and when a script fails.

## Structure (short page)

1. App bar: small icon and name, a few links. On a phone fold the links into one menu button.
2. Hero: icon as an object, name, a kind line ("CLI for coding agents"), one pitch sentence, one short sentence of how, the one filled action, platform need and fine print under it.
3. The signature object, directly under the action.
4. Four to six short blocks, one question each (what does it print, who may use it, what does it need, how fast, what is left out). Each block is a heading and one or two lines, or a small table of numbers.
5. Footer: licence, source, release notes.

Target: a few screens tall. Cut a block if the reader loses nothing.

## Studying references

Do this before directions (SKILL.md step 2). Method:
- Visit each page with a separate browser profile on its own port, localhost-style isolation from the owner's main browser. Submit, sign in and download nothing. Close the profile and its tabs afterwards.
- Capture 1440 x 900 and 390 x 844 at DPR 2, light and dark where the page supports both, normal and reduced motion. Name files by site and state.
- Read the page's own stylesheet and DOM for facts (colour scheme, fonts, whether a motion media query exists). Say "not found" or "not confirmed" instead of guessing.
- Per reference, write: first screen in 3 seconds, the one idea, icon use, type and layout, motion, phone behaviour, copy and call to action, what is distinctive, what is weak, principles to take, things to avoid.

Cross-cutting patterns seen in this kind of study (verify again; do not assume):
- The meaning is one object. The proof is attached to the picture. The weakest part of every page that has one is the feature grid.
- The icon is a small constant in the nav and one big moment at the top. None animate it.
- One accent per page, for meaning. First sentence strong, the rest grey. Short pages win. The action is plain and repeated. The platform need sits under it.
- The phone cuts the interactive or heavy part first. Plan for that first.

Worked examples (public pages, principles only):
- A fast editor's page puts a benchmark card over its own screenshot, with the method link and a replay. Take: proof beside the picture, one accent for the winner, "left out on purpose". Avoid: bars against named rivals you did not measure; losing the numbers on a phone.
- A menu-bar utility's page has a hand-built, live version of its feature, with a hint that it is interactive. Take: operate one true piece; icon echoes the behaviour. Avoid: a generic eight-up feature grid; a demo that needs a pointer.
- A terminal's page has an accordion of plain sentences, each opening a real command with its real output beside a staged scene. Take: command, result and scene agree. Avoid: eight thousand pixels, staged output not labelled as staged.

## Three directions

Present three, each different in the signature idea. For each: first screen, signature moment, what moves (with durations) and what Reduce Motion does, real vs staged with the label ("Example output", "One real run", "Real capture"), effort, risk, and fit with the design language (anything beyond the kit is a proposal with a "Drawn" tag). Recommend one, usually the cheapest that shows the meaning, plus the lowest-cost proof card from another. Keep one as the second step.

## Proof and numbers

- Verified only, from a run you can name (machine, version, count, median).
- Re-measure when the code changes, or put the version on the number. A page that states a time must be updated on release.
- Keep one table. README, page, posts and store text quote it; none restate it differently.
- A privacy or "no telemetry" claim needs a check you actually ran. Otherwise leave it off.
- Say what is not supported. State the platform need under the action.

## Install block

- One box above the fold with the command, one Copy button (the page's one filled button).
- Two methods (package manager, script): a segmented picker. Put both commands in one grid cell so the box is as tall as the taller one in both states, and nothing moves. Measure it.
- Recommend one first and say why in the hint. The other is one click away.
- Copy confirms in place ("Copied") and keeps its width.

## Link card and metadata

- Each product has its own 1200 x 630 link card (`og:image`, `twitter:image`), built from the icon, name and page line. Never reuse another page's card: chat apps and X cache a card for days.
- The favicon, touch icon and app bar icon come from the chosen icon build, not hand copies.
- The card is live before the link is shared.

## Mobile

- Designed at 390 wide, not shrunk from desktop. Stack to one column. Terminal lines wrap, nothing scrolls sideways.
- Tables keep two columns and the numbers never wrap.
- A demo has a tap path. A hover-only detail is a hint, not the only way.
- Check both iOS Safari and Android Chrome widths when the page has interaction.

## 404 or placeholder pages

If the page exists today as a not-found page, draw it as "Today" beside the proposal, desktop and phone. Update the site's index, sitemap, README and the install script's docs in the same change.
