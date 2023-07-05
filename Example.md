Here's a basic extension using libpanel:
```js
const { QuickToggle } = imports.ui.quickSettings;
const ExtensionUtils = imports.misc.extensionUtils;
const Self = ExtensionUtils.getCurrentExtension();
const { LibPanel, Panel } = Self.imports.libs.libpanel.main;

class Extension {
    constructor() {}

    enable() {
        LibPanel.enable();
        this.panel = new Panel("example-panel");

        const button1 = new QuickToggle({ title: "Example" });
        const button2 = new QuickToggle({ title: "Second row" });
        this.panel.addItem(button1);
        this.panel.addItem(button2);

        LibPanel.addPanel(this.panel);
    }

    disable() {
        // We need to manually destroy the panel because `LibPanel.disable()` may not actually disable libpanel
        // if there is still extensions using it.
    	this.panel.destroy();
        LibPanel.disable();
    }
}

function init() {
    return new Extension();
}
```