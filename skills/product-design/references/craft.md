# Craft fundamentals

The defaults to design from. Short on purpose. For depth: `frontend-design` (direction), `make-interfaces-feel-better` (details), `apple-design` (motion and materials), `accessibility`, `web-design-guidelines` (audit).

## Hierarchy
- One thing is loudest per screen. Rank everything else below it. Squint test: blur the page; the loudest thing should still be the one you meant.
- Size, weight and colour do the ranking. Use two or three levels of text, not six.
- The primary action is the only filled control. Secondary actions are outlines or text.
- Group by proximity first (space), then by lines or boxes only if needed.

## Restraint
- Remove until it hurts, then put back one thing. Every element has a job.
- One accent colour, for meaning. No decoration that carries no information.
- Quiet grounds: a calm surface lets the one signature object read.

## Typography
- One family, two or three weights. A tight negative tracking at large sizes, normal at body. Line height around 1.5 for body, 1.1 to 1.25 for headings.
- Body 16 to 18 px on a page. A narrow column, around 60 to 75 characters, left-aligned. Do not centre paragraphs.
- Tabular numerals for numbers that line up. Sentence case.
- A heading's second thought in a quieter tone beats a longer heading.

## Spacing and rhythm
- Use the spacing scale, not ad hoc numbers. Pick a base unit and keep the steps few.
- Space between groups is larger than space within groups. Equal gaps read as a list; varied gaps read as structure.
- Generous top and bottom space on the hero. Dense is for tools, not for a first impression.
- Containers have a stable height across states. Reserve space instead of letting content push.

## Colour and contrast
- Define colour by role (text, secondary, surface, border, accent, good, warn), not by hue. Each role has a light and a dark value.
- Measure contrast: 4.5:1 for text, 3:1 for large text and controls. Secondary text must pass too.
- Dark mode is its own palette, not an inversion. Swap images with the mode.
- Colour never carries meaning alone; pair it with a shape, label or position.
- A colour the surrounding ground does not have reads as stuck on. Reuse the ground's colours.

## Motion
- Motion shows change: what appeared, moved, or finished. If it only decorates, remove it.
- Short (100 to 300 ms for UI, up to about 700 ms for a once-only entrance), eased, interruptible, never blocking.
- Plays once. Loops need a pause control.
- `prefers-reduced-motion` gets the final state or a plain fade, tested.
- Animate transform and opacity. Never animate layout.

## Accessibility
- Everything works with the keyboard in a sensible order, with a visible focus ring.
- Controls have names and values for screen readers; decorative images are hidden.
- Targets at least 44 px on touch. No hover-only content.
- Text resizes and wraps without loss. Respect Increase Contrast, Reduce Transparency and Reduce Motion where the platform has them.

## Copy
- A button is a verb. A title is a statement. A caption says what to notice.
- Cut every word that does not change what the reader does or believes.
- Say the specific thing: a number, a version, a command. Remove adjectives that any product could claim.
- Errors say what happened and what to do, in one line, with no blame.
- No em dashes. Use two short sentences.

## Worst cases
Before showing, feed it the worst data: the longest name, an empty list, a huge count, a non-Latin string, a slow network, an error. `break-ui` does this systematically.
