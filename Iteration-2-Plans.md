These are Jacob's notes about what we might want to do for iteration 2.

---

## Minor Refactors (Implementation changes)

Fix type abstractions on variables; if something can be typed more generically than it is, change it.
	- In particular, all instances of `ArrayList` as the type of a variable or public function (and most private functions) should be `List`s instead.
	- This is one of Java's major advantages; we shouldn't waste it.

Remove any arrays (`[]`) that remain in our core code. Arrays are fine in test cases.

Refactor `StoredProcedures` so not all of the methods begin with "`proc`".

## Major Refactors (Structural changes)

**General refactor for cleaner design.** (This is part of what is expected.)
- After this iteration, the other major refactors listed here should not require significant changes elsewhere in the code.

Make Rooms contain rather than inherit from Nodes.
- Remove the `instanceof` tests in the UI Controllers. This will be easier after the previous item.
	- This might be done best by adding a `Drawable` interface.

## Major Additions

Floors—this is what we're supposed to add.

Add a tag system for rooms, to make icons easier to add, and to allow a "closest bathroom" button.

## Non-code Changes

I'll fix up the style inspections to be less annoying in certain cases (clarifying parentheses and missing "this").
