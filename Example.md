Here's a basic example of an extension using libpanel:
```js
const { QuickToggle } = imports.ui.quickSettings;
const ExtensionUtils = imports.misc.extensionUtils;
const Self = ExtensionUtils.getCurrentExtension();
const { LibPanel, Panel } = Self.imports.libs.libpanel.main;

class Extension {
    constructor() {}

    enable() {
        LibPanel.enable();
        const panel = new Panel("example-panel", 2);

        const button1 = new QuickToggle({ title: "Example" });
        const button2 = new QuickToggle({ title: "Second row" });
        panel.addItem(button1);
        panel.addItem(button2);

        LibPanel.addPanel(panel);
    }

    disable() {
    	// This will destroy the created panel as long as it's in the grid
        LibPanel.disable();
    }
}

function init() {
    return new Extension();
}
```