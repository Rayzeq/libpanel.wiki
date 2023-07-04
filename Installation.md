1. Install libpanel in the desired location within your source tree. In the following instructions, it is assumed that you'll install libpanel in `./libs/libpanel/`. However, you can choose any location you prefer.
   * Option 1: Manual Copying

     Manually copy the files to the `./libs/libpanel/` directory. If you choose this option, make sure to delete the `org.gnome.shell.extensions.libpanel.gschema.xml` file, as it is already compiled.
   * Option 2: Git Submodule

     Add the library as a git submodule by executing the following command:
     ```bash
     git submodule add git@github.com:Rayzeq/libpanel.git ./libs/libpanel/
     ```
2. Update your build system to include libpanel. If you are using `gnome-extensions pack`, ensure that you add `--extra-source=libs` to your build system command, if it's not already present.
3. If you have added libpanel as a git submodule, include the following command in your build system to remove unused files from the compiled extension:
   ```bash
   zip -d path_to_your_compiled_extension.zip "./libs/libpanel/.git" "./libs/libpanel/org.gnome.shell.extensions.libpanel.gschema.xml"
   ```

That's it! You have successfully added libpanel to your extension, you can now use it. You can import libpanel objects just like this:
```js
const { LibPanel, Panel } = Self.imports.libs.libpanel.main;
```