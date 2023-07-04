This file contains utility functions used by libpanel, but you can also use them.


`split(string: string, sep: string, maxsplit: number) -> string[]`
------------------------------------------------------------------

This function behaves like Python's `str.split`.


`rsplit(string: string, sep: string, maxsplit: number) -> string[]`
-------------------------------------------------------------------

This function behaves like Python's `str.rsplit`.


`array_remove(array: object[], item: object) -> bool`
--------------------------------------------------

Removes an item from an array and returns `true` if it has been removed, and `false` otherwise (e.g., if it wasn't present).


`array_insert(array: object[], index: number, ...items: object[])`
---------------------------------------------------------------

Inserts items into an array at the specified index.


`get_stack() -> object[]`
-------------------------

Returns a list of objects representing a parsed call stack. Each item in the list has the following structure: `{ func: string, file: string, line: number, column: number }`. The items in this list represent the inner-most to outer-most contexts and do not include the scope of the function itself.


`get_extension_uuid() -> string`
--------------------------------

Gets the UUID of the first extension found in the call stack. This is useful in libpanel because `ExtensionUtils.getCurrentExtension()` always returns the extension that loaded libpanel first.


`get_shell_version() -> { major: number, minor: number}`
--------------------------------------------------------

Gets the version of gnome-shell.


`add_named_connections(patcher: patcher.Patcher, object)`
---------------------------------------------------------

The name is a lie. This don't add named connections, but tracked connections. Methods that are added on `object` are a replacement for `connect`, `connect_after`, and `disconnect`. Here's those methods:

  - `connect_named(source: GObject.Object, signal: string, callback: Function) -> number`

    This is equivalent to `source.connect(signal, callback)`, but the connection can be later removed using the new methods. It also returns an id that can be used with (and only with) `disconnect_named`.

  - `connect_after_named(source: GObject.Object, signal: string, callback: Function)`

    Just like `connect_named`, but with `connect_after`.

  - `disconnect_named()`

    Disconnect every signals added by this object.

  - `disconnect_named(id: number)`

    Disconnect the signal identified by `id`. No effect if there is no signal with this id.

  - `disconnect_named(source: GObject.Object)`

    Disconnect every signals connected by `this` on `source`.

  - `disconnect_named(source: GObject.Object, signal: string)`

    Disconnect every signals named `signal` connected by `this` on `source`.

  - `disconnect_named(source: GObject.Object, signal: string, callback: Function)`

    Disconnect the signal named `signal` that calls `callback` connected by `this` on `source`. No effect if not present.


`get_settings(path: string) -> Gio.Settings`
--------------------------------------------

Create a settings object from the path to its schema.


`find_panel(widget: Clutter.Actor) -> Panel`
---------------------------------------------------------

Find the panel that this widget is a child of. Will return `undefined` if the widget isn't inside any panel.