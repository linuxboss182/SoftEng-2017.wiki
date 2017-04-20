- remove commented-out debugging statements (and non-commented ones)
- Remove commented-out code where possible


Move scroll listeners and zoom listeners to MapDisplayController
In general, use the MapDisplayController more effectively.

Unify the UserControllers. Start and Destination should be one controller, possible separated by a toggle button.

Try to eliminate state variables

Give UserMasterController a installPaneListeners(). In general, UserMasterController (and EditorController) need better organization, even if we don't split them into separate classes.


Bug: after finding a path, the ends aren't always shown the right place (they're offset a bit)

