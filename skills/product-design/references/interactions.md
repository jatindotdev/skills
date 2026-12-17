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

## Openings and morphs

An opening is the first thing anyone sees. If it stutters, the whole page feels cheap.

- **A morph is one thing becoming another.** If the first shape fades out while the second fades in, that is a cross-fade, and people notice. Build the first shape out of the same pieces as the second: the same count, each lying exactly under what it becomes. Then change their corners, fill, colour and gaps.
- **Change one thing after another, as one shape.** First the shape fills, whole, towards a point that means something. Then it divides. Filling piece by piece with a stagger leaves stair steps and slits.
- **When one shape closes onto another, end on its exact outline:** same centre, same size, same corner, worked out from the same values. All sides arrive together, and the target waits until they have. Closing to a nearby point looks misaligned even when the target hides the end.
- **Take on the new colours while filling,** so there is never a full screen of plain white or black in between.
- **Keep the real content see-through over the pieces** and swap at the moment both look identical.
- **Nothing pops in and nothing holds still.** The first shape eases in, and each part starts before the last one ends.
- **Only transform, opacity and clip-path.** Animating left, width or height lays the page out again on every frame.
- About 1.5 seconds at most. Play it once. Skip it when people arrive from another page of the site.
- **A press during the opening ends it** and does what was asked. Widening the window later does not replay it.
- **Rest on the result.** Style the end state as the normal one and let a script hold the start. Then no script, a failed script and reduced motion all show a finished page.
- **Film it.** Pause every animation, set each one's time, and tile about twelve stills. Faults show at once: a dot that slides while it should grow, pieces that float apart, a label that arrives early.
- **Time true first loads,** not replays: replays are warm and hide the stalls visitors get. Look at the slowest frames, not the average.

CSS that catches people out:
- `translate` applies before `scale`, and `transform` after it. Move with `translate` if another animation scales the same element, or the scale shrinks the move too.
- `rotate` applies before `transform`, so a rotated thing falls sideways when `transform` moves it. Move it with `translate`.
- A reduced-motion rule for `*` does not reach `::before` and `::after`. List them, and recheck after adding one.

## Easy to miss

- **Forced colours:** text shadows and backgrounds disappear. Anything that carries meaning needs a real element or a system colour.
- **Reduced motion:** same results, at once.
- **Focus:** a focus listener makes an SVG shape focusable. Listen on the real controls only, and walk the Tab order afterwards.
- **Screen readers:** decorative arrows and icons are hidden. State that shows in the picture is also in text.
- **No script:** controls that need it start disabled, and the page still makes sense.

## Check

At 320, 390, 600, 768, 1024, 1280, 1440 and 1920 wide, a short laptop (1280 x 640) and a phone held sideways. Measure overlaps between text and pictures with a script in every state, not by eye. At each: nothing shifts on copy, run, reset or failure, and nothing overflows. Then light and dark, touch, keyboard, rapid repeats, forced colours and reduced motion.
