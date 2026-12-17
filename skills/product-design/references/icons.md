# Icons and logos

An icon is an identifier, not an explanation. Build and export with the `app-icons` skill; this file is the design thinking around it.

## Process

1. **Brief.** What the product does in one behaviour. The family it sits beside. Where the icon shows: for a CLI that is the repo avatar, the site tile and a browser tab, so 16 px weighs most.
2. **Concept board, not a chat description.** Draw the sibling icons beside the candidates, on a board that shows today next to the proposals. Four distinct concepts, each with a name, a type (symbol, letterform, pictorial, abstract), one line of idea, how it sits beside the siblings, and one honest risk. Longlist the rest in one line each and say why they were dropped.
3. **Flat first, greyscale first.** Judge shape before colour. Accent parts take the ink in the first pass. Colour is a hint only.
4. **Tests at 16 px and in one colour** before anything else: 64, 32, 16, a tab strip, light and dark, one colour, mirrored, at actual size beside the siblings' 16.
5. **Recommend one** with the reason and the risk, and name a second choice. Wait for a pick.
6. **Then the finish** (depth, material, light), then every platform file from one build.

## Before drawing a new one

When the icon and its page don't match, try the current icon in the page's own colours first. It keeps the recognition already earned and costs one build. Draw new concepts only if the shape fails.
- Take the ground, face and accent from the page. Test the accent in two or three tones: a bright accent that works as text can be heavy as a lit ball, and the page's dark-mode tone is often the better one.
- One product, one mark. If the page header uses a different drawing from the icon, replace it.
- Be honest about the options at 16 px. Name what each reads as (a letter, a lock, a wallet), and say when keeping today's is the better choice.

## Choosing the idea

- Echo the product's behaviour, not its category. A phone for a phone tool, a terminal for a CLI and a padlock for access are stock. A badge seated in a corner says "one driver holds this".
- Distinct from the family and the category: shelf test beside siblings and competitors.
- Same weight as the family (solid tile beside solid tile), same corner logic.
- The icon can be the page's demo. If it can move to explain the product, design it so the moving part is a separable layer.

## State each concept's risk honestly

Say it before the owner finds it. Examples that recur:
- A badge in a corner reads as an unread notification dot. The ring gap and the badge colour must say "seat", not "unread".
- A ring with a small gap closes up at 16 px and reads as a record or radar dot.
- A wide, short shape (prompt, chevron) is smallest at 16 px and close to a stock glyph.
- A padlock is the most common icon and collides with any credential product in the family.

## Finish rules

- **Flat in small places, one rich moment.** Tab, nav and avatar use the flat or scaled-down full icon; the page shows the depth finish once, big. Never draw a separate small version.
- **One accent, for meaning only.** The one coloured part is the live or owned thing. Not decoration.
- **A third colour the ground does not have reads as stuck on.** Prefer a cut-out that shows the real tile or page behind it over an extra disc or ring in a new tint.
- **One light.** One direction for highlights and shadows, shared by the family.
- **One build makes everything.** Generate every size and every format from one source. Hand-resized or redrawn copies drift.
- **Every copy in every repo is updated together:** app repos, site, org profile, studio tile, dashboards, store art, README header, favicon, link card. List the places; add new ones to the list.
- **Show it on every ground** it must live on: light, dark, a coloured poster, a tab at 16, the repo avatar.

## "This looks off": optical versus geometric

When someone says it looks off, do not nudge by eye.
1. **Measure the geometry:** centres, radii, gaps and offsets in pixels from the source, and the rendered pixels.
2. **Name the effect** that creates the perception: an offset shadow, an extra tint disc, a highlight on one side, a ring that is concentric on paper but not in light.
3. **Render variants side by side** in scratch files that are not committed. Same size, same ground, labelled.
4. **Fix the cause** in the source, not the symptom, then re-run the size and ground tests and the build.
5. Tell the owner what it was: the measurement, the effect, the variant chosen.

Common causes: a shadow centred on a different point than the shape it belongs to; a dark ring added around a cut-out that should show the tile; a highlight that makes a round part look off-centre; a geometric centre that is not the optical one (round and pointed forms need 1 to 3 percent overshoot).

## Icon check before it goes on a board as final

Sizes 1024, 128, 32, 16 (16 and 32 at actual size and at 8x nearest-neighbour beside the 128); light and dark grounds; the one-colour mark; the platform's tinted or mono previews; the right renderer for the finish (blurs and masks need a renderer that supports them). Say which checks ran and which could not.
