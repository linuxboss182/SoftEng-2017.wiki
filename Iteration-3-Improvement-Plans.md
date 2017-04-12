Jacob's ideas and notes

### UI/Application
- Make the map bigger.
- Make the "Change Starting Location" button wide enough for the text it contains.
- Make the room list a table showing floor numbers, or a list of common locations.
- Hide the current destination when setting a starting location (#131)
- Read professionals from a file. (#85, mostly)
- Add a "help" popup. (It could just be an annotated image of the app, or, to make it a proper feature, it could be a walkthrough.)

### Internals/Refactoring
- Remove unused/unwanted classes.
- Make `Room`s' shapes be javafx Nodes with Labels, instead of StackPanes.
- Stop magic-coding the kiosk.
- Stop magic-coding elevators (I don't actually have a problem with this, but it seems like a good idea.)
- Make the directory a proper singleton.

### Miscellaneous
- Don't show icons for intermediate floors (I've got this)
- Force the algorithm to go straight by elevator first.
- Add icons to rooms, both in the UI and the database. (#132)
- Add departments to rooms, and display directory as dropdowns/popups from departments. (probably a bit much)
- Add the ability to have nodeless rooms.
- Examine all TODOs.

### New Features
- ???