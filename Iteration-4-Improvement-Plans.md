Jacob's ideas and notes

(Currently not including any new features.)

### Shortlist
These are changes we should be able to do _right now_.
- Make DatabaseWrapper a singleton again (not by merging `dev/db-singleton`)
- Move Floor classes to `entities`.

### Planning
- **Carefully** consider the weights of various tasks, and the order they must be done in
- Decide beforehand _every_ major change that will be made
- Eliminate half-button problem

### UI/Application/Fixes
- **Actually add all professionals and rooms**
- Make buttons wider so the text doesn't get truncated
- Fix text directions (this can be started before refactoring)
- Put text directions in a scrollable box
- Draw paths by "path portion", not by "all nodes in path on floor"

### Internals/Refactoring
- Remove excessive controller state (makes extending the application _much_ easier)
- Move Floors to entities/`Directory` (certainly move to entities; adding to directory is lower-priority, but very good)
- Move code to `MapDisplayController` (very useful for making code extensible)
- Re-fix icons to go mostly through the Icons class, which probably should be accessed via the `Directory` or `Room`

### Miscellaneous
- Examine all TODOs.

## Major Goals

(As given by Professor Wong)

- Visitor vs Professional interface
- Move obvious map-to-map navigation (I think we already have this down)
