# Visuals that teach

A picture earns its place when the student can answer something from it that the words alone left
fuzzy. Before drawing, finish this sentence: "After seeing this they will see that ___." If nothing
fills the blank, do not draw it.

## Pick the kind from the idea

| The idea is about | Draw |
|---|---|
| How a change in one thing changes another | Graph with a slider |
| An algebra move that looks like a trick | Area model, balance, number line |
| Parts of something | Labeled cutaway |
| A process or cycle | Stepper, one stage at a time, with what goes in and comes out |
| Cause and effect | Left-to-right chain, effects branching |
| Two things people mix up | Side by side, same layout, only the difference colored |
| Order in time | Timeline to scale |
| Which method to use | Decision tree that ends in the methods on the map |
| How everything fits | The coverage map itself |
| A worked solution | Rows of step, work, reason, with tracked colors |
| A text passage | The passage marked up, colors matching the claims below it |

"How does it work" wants a drawing of the mechanism. "What are the pieces" wants labeled boxes.

## Color

Two separate uses. Do not mix them in one picture.

**Role colors** frame the lesson: blue idea, purple rule, green step or correct, amber connection, red
trap.

**Tracking colors** follow one thing through a picture. Give each important quantity or part a color the
first time it appears, then use the same color in the diagram, the formula and every line of work. Three
tracked things at most; four is noise. Everything else stays neutral gray. Avoid red and green as a pair
for tracking, since some readers cannot tell them apart and they already mean wrong and right.

Back every color with a label or shape, so it still reads in gray. Must work in light and dark: use the
renderer's own color classes or theme variables instead of fixed hex on text.

## Making it easy to read

- One idea per picture. Two ideas, two messages with a picture each.
- Build it up. Plain version first, then add one layer at a time, in a stepper or a second picture.
- Put labels on the thing, not in a legend across the page.
- Real numbers from the example being worked, not a, b and c, the first time through.
- Short labels in the picture, explanation in the message under it.
- Ask for a prediction before they touch a slider: "What happens to the curve if a is negative? Guess,
  then drag."

## Math in pictures

Build fractions from two stacked spans with a line between, and use `<sup>`, `<sub>` and Unicode.

## Check before sending

- Does every number in the picture match the worked example? Compute coordinates, do not eyeball them.
- Are graphs to scale, intercepts and vertices where the math says they are?
- Is every arrow pointing the way the cause goes?
- Any label overlapping, cut off, or sitting on a line?
- Does it still read on a phone, about 360 pixels wide?
- Would a student copying this picture onto the test get the points?
