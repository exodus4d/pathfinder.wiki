> **Important:** Custom plugins require _Pathfinder_ `≥ v.2.0`!

### What are "plugins"?
Plugins are **_extensions_** in form of **_UI modules_** (users can interact with) that provide some _custom features_ which are currently not implemented in _Pathfinder_. 

As of `≥ v.2.0` _Pathfinder_ provides a simple API for plugins where self hosted installations can configure plugins.

Just as the default modules (e.g. "_Signature reader_", "_Route finder_", "_Killboard_",…), custom plugins render its **own** UI module/panel, that relates to the current active **system** or **connection** on the map.

### Limitations
- The "plugin system" is still `[BETA]`, the API interface for loading/updating custom plugins might change at **any** time! - Make sure to **test** your plugins after _Pathfinder_ was upgraded.
- At this point custom plugins should not make any backend/ajax calls to _Pathfinder_! All data, a plugin has access to, can be accessed by the **_plugin API_**.

### Demo
There are two _custom_ plugins/modules available for developers, that can be activated through the "layout settings" popover. They should be used as boilerplate and demonstrate how plugins/modules interact with the the **_plugin API_**.