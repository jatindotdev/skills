# Product and landing pages

Read before drafting a page. Goal: someone lands, understands what the product means, trusts it, and does the one action.

## Find the product’s identity

- Start with one real use. What does the person see, what does the product do, and what changes? Collect the actual input, output and visible result before sketching. Find the moment someone would point to while explaining it.
- Decide what the page inherits. A family layout helps recognition and costs less to maintain. An independent page can make a distinctive behaviour easier to understand. Explain the trade-off. When approved, let the product own its navigation, type, spacing, colour, imagery and voice. Record the exception locally. Keep accessibility, performance and truthful claims in either direction.
- Give each choice a job. A type contrast can separate a human request from machine output. An accent can connect a command to its target. An object can teach someone how to operate the demo. Remove styling that competes with that moment.
- Cover the logo and read the page without the headline. What still identifies the product? If the answer is just a familiar category aesthetic, return to the real use.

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
- For a CLI, look beyond the terminal. If a command changes something visible, show both sides and make their relationship obvious.
- Keep a static state that tells the same story, so it reads on a phone, with Reduce Motion, and when a script fails.

## Compose around the proof

Lead with the name, a plain promise, one primary action and enough evidence to understand the promise. The demo can be the hero. Let its shape determine the layout. Use the rest of the page to explain the same task or answer doubts in the order they arise. Cut a section if the reader loses nothing.

## A home page for several products

The page belongs to the studio, so its idea comes from the studio's own mark or name, not from one product and not from a borrowed picture.

- **Look at the logo first.** Its shape can be the layout and its parts can be the controls. A mark that is a home with a dot in it became a page of rooms, with the dot as the open room's button.
- **Do not decorate with a scene.** A generated illustration with a building per product says nothing about the products, needs new art for each one, and looks like everyone else's. Restraint reads as confidence: flat colour, one sentence, one button, one size of heading.
- **One product at a time,** each in its own colour, with a real moment from the app: the result it gives, not its home screen.
- **The products you are not looking at need design too.** An icon and a name on a tall empty panel reads as unfinished. Draw each product's own mark at the panel's size and let it act out what the product does on hover and focus, and once by itself after the page opens, so people learn that the panels are alive.
- Keep the product's name in view when it is open. Say what the studio is in one line. Check what today's page links to (downloads, policies, support) and tell the owner what leaves.
- Say how many products the layout holds before it has to change.

## Studying references

Do this before directions (SKILL.md step 2). Method:
- Visit each page in a separate browser profile on its own port, apart from the owner's main browser. Submit, sign in and download nothing. Close the profile and its tabs afterwards.
- Capture 1440 x 900 and 390 x 844 at DPR 2, light and dark where the page supports both, normal and reduced motion. Name files by site and state.
- Read the page's own stylesheet and DOM for facts (colour scheme, fonts, whether a motion media query exists). Say "not found" or "not confirmed" instead of guessing.
- Per reference, write: first screen in 3 seconds, the one idea, icon use, type and layout, motion, phone behaviour, copy and call to action, what is distinctive, what is weak, principles to take, things to avoid.

Cross-cutting patterns seen in this kind of study (verify again; do not assume):
- The meaning is one object. The proof is attached to the picture. The weakest part of every page that has one is the feature grid.
- The icon is a small constant in the nav and one big moment at the top. None animate it.
- One accent per page, for meaning. First sentence strong, the rest grey. Short pages win. The action is plain and repeated. The platform need sits under it.
- Check which part of the proof survives on a phone and whether the action is still easy to find.

Worked examples (public pages, principles only):
- A fast editor's page puts a benchmark card over its own screenshot, with the method link and a replay. Take: proof beside the picture, one accent for the winner, "left out on purpose". Avoid: bars against named rivals you did not measure; losing the numbers on a phone.
- A menu-bar utility's page has a hand-built, live version of its feature, with a hint that it is interactive. Take: operate one true piece; icon echoes the behaviour. Avoid: a generic eight-up feature grid; a demo that needs a pointer.
- A terminal's page has an accordion of plain sentences, each opening a real command with its real output beside a staged scene. Take: command, result and scene agree. Avoid: eight thousand pixels, staged output not labelled as staged.

## Three directions

Hold the task and evidence constant. Change what visitors experience. For each direction describe the opening view, the thing to try, its result, visual choices, motion and static fallback, effort and risk. Include keeping the current page as a baseline. Recommend a shortlist based on clarity, distinctiveness, ease of use on a phone and upkeep.

### Compare the finalists

- Draw the agreed shortlist side by side on the existing canvas beside real captures of today. Give each a finished first screen, the rest of the page, desktop and phone layouts, and light and dark appearances.
- If the idea depends on interaction, let the reviewer try it. Reuse a small recorded session. Label excerpts and simulated controls. Show a meaningful first frame, the action, the result and a way back. Keep demos local and separate from real installs, writes or sessions.
- Give each concept the same test. Can someone explain the product in three seconds, discover the interaction, predict what will happen, see what changed and find the primary action? Check with touch, keyboard and no motion. Recommend the strongest answer and name the trade-off.
- Agreement to explore authorizes the prototypes. Build the selected direction after approval. Compare fresh captures against it, including intermediate widths, copy failure and repeated interaction. Put the built captures beside the design. Preserve existing routes, verify the link card and check inbound links when publishing is authorized.

### Captures that tell the truth

- **Draw desktop at a real desktop width.** Scaled-down pages hide colliding letters, uneven baselines and the fold.
- Open every before and after capture and look at it. A "light" capture that is really the dark page passes every automatic check.
- Before and after in a scene are the same size and the same screen, so only the thing that matters changes.
- If a scene needs a drawn stand-in, look for another true moment first. There is usually one already captured.

### Make a capture move

A still capture can't slide a switch. Keep the capture and draw only the moving parts over it.
- Measure the real control in the capture's own pixels: position, size, radius, inset, colours, light and dark.
- Draw an SVG with the capture as its coordinate space, so it scales with the picture. Put a cover in the row's colour under each part to hide the original.
- Compare a render of the drawn rest state with the bare capture, pixel by pixel.
- The same shapes can take taps, so the picture itself is interactive. Keep the list beside it as the keyboard and screen reader path.

### Example · Device

One recorded session showed a CLI flipping an iOS switch. An editorial version paired the phone with the text an agent reads. Selecting a reference highlighted its control in cobalt. Running the command flipped the switch and showed the change. An instrument version put the same session on a display with physical-looking replay keys. The first made the mapping easier to see. The second made the sequence easier to explore. The reusable decision is which relationship matters most to the visitor. Other products need their own visual choices.

## Proof and numbers

- Verified only, from a run you can name (machine, version, count, median).
- Re-measure when the code changes, or put the version on the number. A page that states a time must be updated on release.
- Keep one table. README, page, posts and store text quote it; none restate it differently.
- A privacy or "no telemetry" claim needs a check you actually ran. Otherwise leave it off.
- Say what is not supported. State the platform need under the action.

## Install block

- One box above the fold with the command, one Copy button (the page's one filled button).
- For two methods, link the secondary one from the guide or use a segmented picker when both need equal visibility. Put both commands in one grid cell so the box is as tall as the taller one in both states, and nothing moves. Measure it.
- Recommend one first and say why in the hint. The other is one click away.
- Copy confirms in place and keeps its width. Beside a command, an icon alone is enough: it turns into a check. A word needs room reserved for its longest version, which shows as a lopsided gap. On clipboard failure, select the command for manual copying. Details: `interactions.md`.

## Link card and metadata

- Each product has its own 1200 x 630 link card (`og:image`, `twitter:image`), built from the icon, name and page line. Its accent and its printed address are the page's, not the parent brand's or the repo's. Never reuse another page's card: chat apps and X cache a card for days.
- The favicon, touch icon and app bar icon come from the chosen icon build, not hand copies.
- The card is live before the link is shared.

## Mobile

- Designed at 390 wide, not shrunk from desktop. Stack to one column. Terminal lines wrap, nothing scrolls sideways.
- Tables keep two columns and the numbers never wrap.
- A demo has a tap path. A hover-only detail is a hint, not the only way.
- Choose the stacking width from what the widest layout needs, not from a device list. Between the two, give the open part its room by slimming the rest.
- Hold a phone sideways. A block taller than the screen never reaches a 50% visible threshold, so whatever waits for it never shows.
- Put stacked text, buttons and picture in normal flow. Absolute positions collide as soon as a line wraps.
- Check both iOS Safari and Android Chrome widths when the page has interaction.

## 404 or placeholder pages

If the page exists today as a not-found page, draw it as "Today" beside the proposal, desktop and phone. Check the site index, sitemap, README and installer docs for stale links. Discuss new navigation or homepage UI separately.
