main
====

This is the main file of libpanel and serves as the entry point for interacting with the library. Other files contain utility functions and classes that can be imported by your extension.

`LibPanel`
----------

This is the main API endpoint. It's a global (shared between extensions) and unique object.

#### `VERSION: number`

The version number of the currently loaded libpanel.

#### `enablers: string[]`

An array containing the UUIDs of the extensions that have enabled libpanel.

#### `enabled: bool`

Indicates whether libpanel is currently enabled. This property is read-only.

#### `enable()`

Enables libpanel, replacing the quick settings menu with the panel grid provided by libpanel. Every enable call must be paired with a corresponding disable call within the same extension.
IMPORTANT: Before using any objects from libpanel, you MUST enable it.

#### `disable()`

Disables libpanel. Once all extensions using libpanel have disabled it, any changes made to the gnome-shell will be reverted.

#### `main_panel`

The main panel object. If libpanel is enabled, it represents the [`Panel`](#panelname-string-ncolumns-number--2) that replaces the main panel. If libpanel is disabled, it refers to the default gnome panel.

#### `addPanel(panel: Panel)`

Adds a new panel to the grid. The panel will be automatically placed in its appropriate position.

#### `removePanel(panel: Panel)`

Removes a panel from the grid.


`Panel(name: string, nColumns: number = 2)`
-------------------------------------------

Represents a panel similar to the quick settings panel. The name must be unique within each extension. All methods available on this class are also backported to the gnome panel.

#### `getItems() -> Clutter.Actor[]`

Returns an array containing all the items present in the panel.

#### `addItem(item: Clutter.Actor, colSpan: number = 1)`

Adds a new item to the panel with the specified column span. If your item has a popup menu, it should be accessible as `item.menu`, which is automatically set by `QuickSettingsItem` when inheriting from it or any of its descendants.

#### `removeItem(item: Clutter.Actor)`

Removes an item from the panel. This method _**must**_ be called when removing an item without destroying it.

#### `getColumnSpan(item: Clutter.Actor) -> number`

Retrieves the column span of an item. Calling this method when `item` is not a child of the panel will result in an error.

#### `setColumnSpan(item: Clutter.Actor, colSpan: number)`

Sets the column span of an item. Calling this method when `item` is not a child of the panel will result in an error.