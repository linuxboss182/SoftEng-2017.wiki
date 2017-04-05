These re Jacob's notes about what we might want to do for iteration 2.

All instances of `ArrayList` as the return type of a public function (and most private functions) should return `List` instead. The same goes for anything that can be abstracted to a more generic interface.

Refactor `StoredProcedures` so not all of the methods begin with "`proc`".

General refactor for cleaner design.

Make Rooms contain rather than inherit from Nodes.