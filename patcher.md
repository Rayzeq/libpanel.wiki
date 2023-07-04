This file only contains the patcher class.

`Patcher`
---------

The Patcher class is used to patch objects in various ways. Each patching method requires a unique identifier (sometimes optional) per instance.

#### `replace_method(object, new_method: UnboundFunction, patch_name: string = undefined)`

Replaces (or adds) a method on `object`. The name of the replaced method is the same as the one of `new_method`. The original (already bound) method is passed as the first argument to `new_method`.

You can't patch the same method on the same object twice on the same patcher, unless you explicitly pass a patch name. Do note, however, that it's not a good idea because the method could be unpatched in the wrong order, which will cause the original method to be definitely lost (unless you manually unpatch it in the reverse order that you patched it).

#### `unpatch(name: string)`

Reverses the patch with the specified name.

#### `unpatch_all()`

Reverses all the patches applied by this instance.
