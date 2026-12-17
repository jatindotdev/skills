# Boards, reviews and approval

How to show a design before it is built, and how it is checked. If the project has its own board guide and checklist, that one wins; this is the default.

## What a board is

A drawing on the project's existing design surface (plain HTML boards on a kit, a canvas, a design file). Never create a new tool or canvas for it. It shows **today's state next to the proposal**, from real captures of the shipped thing, never a redraw from memory.

A board that is done:
- **Real captures** where the thing exists. A state not built yet is drawn over a real capture and tagged "Drawn".
- **Light and dark** side by side, same state. Websites also get desktop and phone.
- **Every state:** default, hover, focus, loading, error, empty, plus any the component lists. A state left out is named with the reason.
- **A caption per figure,** one short sentence on what to notice. Labels say Today or Proposed. Tags say Real or Drawn.
- **A behaviour paragraph:** what the surface is for, how it opens and closes, keyboard, what moves and how long, what happens on failure, what Reduce Motion does.
- **Kit values only:** every colour, size, radius and type style comes from the design language. Anything else is a named deviation or an approved new piece.
- **Example data is labelled** as an example.
- **Contrast measured and stated:** ratio per text colour on its surface, both modes. Text 4.5:1, large titles and controls 3:1.
- **Heights measured:** alternates (tabs, pickers) keep one height. Record the numbers.
- **Copy follows the copy rules.** Short, no em dashes.
- **Pictures first:** an intro of two lines at most. Decisions, copy and notes go on a second text board, with open questions last, each with a proposed answer.
- **Not too tall:** split at a section break before a board gets unreadable.
- **In version control,** pushed so the owner opens a link. Send the direct link to each board, on its own line. Pushing is not approval.

## Proposals and deviations

List what the project needs that its kit lacks. Each is a proposal: the nearest kit piece, why it will not do, and the cost of a deviation. Nothing new is built without the owner's instruction. After approval the piece is promoted to the kit or marked one-off.

## The independent review (twice)

1. **Review 1, the drawing,** before the owner is asked to approve.
2. **Review 2, the built thing,** before it merges or ships.

Who: a fresh agent that did not draw or build it and has no memory of the work.
Brief: name the files (boards, tokens, contracts, the guide and this checklist). Do not say "these are done" or "check that this is right". Do not include the author's summary. Give a time cap and "do not fix anything".
Output: one line per checklist item, `PASS`, `FAIL` or `NOT CHECKED`, with evidence (a file and line, a measured number, a screenshot path), then a summary with blockers first. "Looks fine" is not evidence. `FAIL` says expected and found. `NOT CHECKED` says why and counts as not passed.
A reviewer who looks at the pictures and presses things finds what the author's own checks pass. Ask for both reviews even when every check is green. The author may fix and ask again. The reviewer does not soften a rule it thinks is wrong; it adds a separate note.

Review 2 adds, against the approved drawing: new captures numbered beside the board's figures; measured sizes, radii, fills and contrast in light and dark; focus order and keys; every state exists in the build; Reduce Motion, Reduce Transparency and Increase Contrast each tried; screen reader names and values; labels do not wrap at the smallest width with the longest string; copy matches the board; motion watched, not only measured; mobile on both platforms, before and after. Then the board is updated with real captures of what was built.

For a page with interaction, the reviewer also presses things: rapid repeats, the outermost pixels of each button, a blocked clipboard, touch, keyboard, forced colours. These find bugs that screenshots can't.

## What blocks approval

Any `FAIL`. Any `NOT CHECKED` on the checks a tool can do. A new piece without the owner's instruction. A deviation that is not recorded. Stale generated files. The owner can overrule a failure; the overrule is written down as a deviation.

## Asking for approval

Say what to look at, with the links. List open questions, each with the proposal and the alternative ("Install first: package manager or script? Proposed: package manager, because it also updates. Alternative: script only, one thing less to explain"). Say what is verified and what is not. Then stop and wait.

## Measure, do not eyeball

Use tools for layout (element inspector, layout overlay, an accessibility-tree dump) and for contrast. Check the page in a real browser on localhost, light and dark, with the keyboard, with Reduce Motion on. Never judge spacing or alignment from a screenshot by eye. Never open a production dashboard to check.

A zoomed or clipped browser capture can disturb the hover state it is recording. When a capture disagrees with the computed style, retake it at native scale before changing code.

## Clean up

Remove what the work made and no longer needs: scratch renders, throwaway files, dev servers (stop by PID or port, never by name), browser tabs and profiles opened for references, worktrees and branches. Report what was kept and why.
