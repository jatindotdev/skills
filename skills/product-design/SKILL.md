---
name: product-design
description: How the owner wants a product designed and presented, for any new or changed look. Use when designing a product page, landing page, app or logo icon, README, docs page, launch or link card, or when asked "how should this look", "what should the page show", "design this" or "review this design". Covers product identity, interactive page concepts, the design-first process (board, references, three directions, review) and the rules for what a page, icon, README, docs and launch must prove.
---

# Product design

Design is deciding what the product means, then showing that one thing honestly. Craft comes second. This skill is the process and the decision rules. For pixel craft use the neighbours: `frontend-design` (aesthetic direction), `make-interfaces-feel-better` (polish details), `apple-design` and `animate` (motion), `accessibility`, `app-icons` (building the mark and its files), `humanizer` (copy tone), `break-ui` (worst-case data). Do not repeat them here; call them at the step that needs them.

If the project has a design language (tokens, a kit, contracts, a design guide), read it first and stay inside it. Anything outside it is a named deviation or something new that the owner asks for. Never tune a value by eye or invent a piece because it seemed to fit.

## Hard rules

1. **Argue before building.** A suggestion, a tester's idea or the owner's own comment is a proposal. Lay out options, drawbacks, edge cases, doing nothing, and end with a recommendation. Build only once it is settled.
2. **A question is not a go-ahead.** A question or a bug report gets a short diagnosis and a proposal. Only a clear "go ahead" means act.
3. **Design first, code later.** Draw on the project's existing design surface (board, canvas, mock): today's screen or page next to the proposal, from real captures. Code starts after the owner approves the drawing. Never open a new tool or canvas for it.
4. **One signature idea per page.** One thing that shows what the product means, with the proof beside the claim. Not a list of sections.
5. **Real or labelled.** Real captures, real output, verified numbers. Anything staged says "Example". Never claim what is not shipped.
6. **A static state first.** Every demo reads without motion, a pointer or JavaScript. Motion is extra.
7. **Independent review before approval.** A fresh agent that did not draw it checks it against the checklist and reports failures first.
8. **Report honestly.** Say what was verified, what was not and what you could not do. "Looks fine" is not evidence.

## Process

Work top to bottom. Each step ends on its check; do not start the next until it holds.

### 1. Brief (what does it mean?)
Write four lines, in plain words:
- **Who** lands here, from where (a repo, a post, an agent's instructions), and what they decide.
- **The meaning:** the one to three things that make the product different. For each, one sentence you could say to a friend.
- **The one action:** install, download, buy. Only one is primary.
- **What is true today:** shipped, measured, not yet. Mark each claim as verified or unchecked.

Check: the meaning fits in one sentence, and each claim is verified or deleted. Ask at most five questions if the owner left gaps; otherwise state assumptions and go.

### 2. Study references (principles, not layouts)
Pick three to five comparable products, ideally the ones the audience already trusts. Capture each at desktop (1440 wide) and phone (390 wide), light and dark, reduced motion on and off, in a separate browser profile on its own port, signing in and submitting nothing. Per reference write five lines: **the one idea**, **the principle to take**, **what to avoid**, **what would not work for your product**, **what you could not confirm**. Never copy layouts, words, animations, imagery or code. Details and a worked example: `references/page.md`.

**Ask the owner for one page they love before drawing anything.** Words like "wonderful" or "stands out" do not say what they mean by it. One link does, and it costs less than three rejected designs.

Check: each reference has all five lines, and one of them is a "would not work here".

### 3. Product identity and three directions
For a page, read `references/page.md` before proposing directions. Find the moment that makes this product worth using. Decide how much identity it should share with its parent site. When the owner wants an independent identity, make that freedom specific to this surface and keep the shared quality standards.
Propose three directions that differ in the signature idea, not in colour. Each says: first screen, the signature moment, what moves, what is real and what is staged, effort and risk, fit with the design language. End with a recommendation and why, and name what you cut.

If the owner rejects every direction, do not polish them. The taste was wrong, not the details. Ask for or study a reference, say what it does that yours did not, name what you will not copy from it, and bring new directions. Then prototype only the recommended one.

Check by hiding the name and logo. Could a competing product use the same page unchanged? Could two directions become identical with a palette swap? Revise either case. Recommend which concepts to prototype and agree on the shortlist.

### 4. Draw it (board first)
Draw today’s state beside the shortlisted concepts at equal fidelity. Use the same real task for a fair comparison. Cover desktop and phone, light and dark, every state (default, hover, focus, loading, error, empty). Captions say what to notice. Examples are labelled. Measure what you claim (heights, contrast), never judge by eye. Rules and checklist: `references/review.md`.

### 5. Review, then approval
A fresh agent checks the drawing and reports. Give direct links, one thing to try in each concept, and your recommendation based on what the prototypes proved. Only then ask for approval, with an open-questions list that has a proposed answer for each question. Do not build before the yes.

### 6. Build, then review again
Build from the approved drawing. A second fresh review compares the built thing to the drawing, with new captures beside it. Update every place that describes it (README, page, store text, docs, link card, posts) in the same piece of work.

## The first screen test (3 seconds)

A stranger sees the product's name, what it is in one line, the proof of the one thing that matters, and one filled action. If the action is install, the command or button is above the fold on desktop and phone. Everything else is below and answers one question each.

## Decision rules

**Hierarchy and restraint**
- One filled button per screen. Everything else is quiet.
- One accent colour, for meaning only (the winner, the live state, the one word), never decoration.
- Short pages. A page that says the most per pixel ends early. Cut sections until each answers a different question.
- Grey the second half: first sentence strong, the rest secondary, when a heading carries two thoughts.
- A feature grid with no proof is the weakest block on any page. Cut it or attach a proof to each cell.

**Proof**
- The proof sits next to the claim, and the method sits next to the number ("median of five runs, this laptop, this version").
- One measured table is the single source for every surface: README, page, posts, store text. Change it in one place; the rest quote it.
- Compare against a rival only if the same harness measured both. Otherwise show your own number with its method.
- Say what is left out on purpose. It reads as honesty and saves support mail.

**Demos**
- A demo shows one true piece of the product: one interaction, one outcome. Say it is interactive and say what is staged.
- Everything that looks pressable works. If four rows light up on hover, all four do something.
- Every result in a demo comes from running the real product once for that exact step. When the real result is disappointing, show it or fix the product. Never write a nicer one.
- Touch has no hover. Give every demo a tap path and a static default that already tells the story.
- Motion carries meaning (what changed, where it went), plays once, is short, and is off under `prefers-reduced-motion` (show the final state). Anything that loops has a pause control. Do not animate the icon in the hero.
- Heavy media (video, canvas) costs a free-tier site. Prefer a few lines of DOM and CSS.

**Layout floor (check before showing any UI)**
- No layout shift: switching tabs, states or loading moves nothing around it. Put alternates in one grid cell so the box keeps the taller height. Measure it.
- Breathing space from the spacing scale. Text fits its box with no awkward wraps; give cards a minimum width rather than squeezing more per row.
- Lists and tables keep their height across states and scroll inside, never past the screen.
- Plan the phone first. Keep the signature idea usable by touch. Simplify the demo or show the decisive state if the full interaction cannot fit.
- Light and dark both follow the OS, and assets swap with the mode instead of inverting.

**Copy**
- Short. Sentence case. No em dashes: two short sentences. A button is a verb plus object.
- Numbers over adjectives. Name the thing in its own capitals. No hype words.
- Install above the fold with the platform need under it ("macOS 15 or later").
- Repeat the action at the end of a long page; a short page does not need it.
- Run it through `humanizer`. If a line could sit on any product's page, make it specific or cut it.

## Surfaces: where to read next

| Designing | Read |
|---|---|
| A product or landing page, a link card, a 404 replacement | `references/page.md` |
| An app icon, logo, favicon, tile, or a "this looks off" report | `references/icons.md` (build with `app-icons`) |
| A README | `references/readme.md` |
| Documentation for a product | `references/docs.md` |
| Hover, press, copy buttons, switches, page openings and morphs | `references/interactions.md` |
| A launch, a post, a clip | `references/launch.md` |
| A board, a review, or approval | `references/review.md` |
| General craft: type, spacing, colour, contrast, motion, accessibility | `references/craft.md` |

Read the reference before the first draft of that surface, not after.

## Order of a launch

Icon, then page and docs, then link card live, then every link pointed at the page, then clip, then the post. The link card must be live before any link is shared. An agent drafts; the owner posts. Details: `references/launch.md`.

## Report format

End with: what was drawn or built, where it is (links on their own line), what is verified (and how), what is not checked, what the owner must decide next (each with a proposal), and what was cleaned up. Verify every item of "what's left" against live state before listing it.
