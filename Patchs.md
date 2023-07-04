When enabled, (_**only**_ when enabled) libpanel will patch a number of things. This is the list of them.

`DND._Draggable`
----------------

 - This class get a new attribute named `_disabled` which can be set to `true` to disable drag & drop for a widget.
 - This pull request is backported https://gitlab.gnome.org/GNOME/gnome-shell/-/merge_requests/2770


`GObject.Object`
----------------

[`utils`](utils)`.`[`add_named_connections`](utils#add_named_connectionspatcher-patcherpatcher-object) is called on this class.