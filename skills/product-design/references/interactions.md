# Small interactions

How hover, press, copy and switches should behave on a page. For timing and easing depth use `animate`.

## Feel

- 120 to 220 ms for most. A knob that travels can take about 300. Nothing else on the page moves.
- Give the one primary action the most personality. Links and demos stay quieter.
- An arrow on an outside link can leave and re-enter. A link within the site gets an underline that draws. The difference tells people where they are going.
- Skip magnetic buttons, custom cursors, confetti and bounce on everything.

## Buttons

- **The button keeps still and its face moves.** Scaling or lifting the button itself pulls the edge away from the pointer: clicks near the edge are lost and hover flickers. Put the transform on an inner element.
- Test clicks 1 to 2 px inside every edge.
- Keep a 44 px minimum height on touch. Recheck it after shrinking an icon or removing a label.

## Copy buttons

- The icon separates on hover, becomes a check on success and returns after two seconds. The width never changes.
- Padding is equal on both sides, measured. Icons carry blank space inside their box: crop the viewBox to the drawing.
- Announce success in a live region outside the button. One inside a button that has its own label may never be read.
- If the clipboard is blocked, select the text and say so.

## Switches and choices

- Match the platform's real control: size, inset and colours from a capture.
- The knob stretches when its leading edge moves before its trailing edge. Two registered custom properties with different durations do this and can be interrupted.
- A new checkmark draws in while the old one fades.
- Hover previews, press acts. When the pointer leaves, return to the last thing that was chosen.

## Easy to miss

- **Forced colours:** text shadows and backgrounds disappear. Anything that carries meaning needs a real element or a system colour.
- **Reduced motion:** same results, at once.
- **Focus:** a focus listener makes an SVG shape focusable. Listen on the real controls only, and walk the Tab order afterwards.
- **Screen readers:** decorative arrows and icons are hidden. State that shows in the picture is also in text.
- **No script:** controls that need it start disabled, and the page still makes sense.

## Check

At 320, 390, 600, 768, 1024, 1440 and 1920 wide: nothing shifts on copy, run, reset or failure, and nothing overflows. Then light and dark, touch, keyboard, rapid repeats, forced colours and reduced motion.
