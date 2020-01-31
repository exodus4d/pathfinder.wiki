> **Important:** Custom plugins require _Pathfinder_ `≥ v.2.0`!

- [What are "plugins"?](#what-are-plugins)
- [Limitations for plugins](#limitations-for-plugins)
- [Demo](#demo)
- [Load/Install plugins](#loadinstall-plugins)
- [Guidelines for development](#guidelines-for-development)

***

### What are "plugins"?
Plugins are **_extensions_** in form of **_UI modules_** (users can interact with) that provide some _custom features_ which are currently not implemented in _Pathfinder_. 

As of `≥ v.2.0` _Pathfinder_ provides a simple API for plugins where self hosted installations of _Pathfinder_ can be configured with custom plugins.

Just as the default modules (e.g. "_Signatures_", "_Routes_", "_Killboard_",…), custom plugins render their **own** module/panel UI. Plugins get auto updated by _PF_ whenever the underlaying map data was changed.

***

### Limitations for plugins:
- The "plugin system" is still `[BETA]`, the API interface for loading/updating custom plugins might change at **any** time! - Make sure to **test** your plugins after _Pathfinder_ was upgraded.
- At this point custom plugins should not make any backend/ajax calls to _Pathfinder_! All data, a plugin has access to, can be accessed by the **_plugin API_**.

***

### Demo:
There are two _custom_ plugins/modules available for developers by default, that can be activated through the "layout settings" popover. They should be used as boilerplate and demonstrate how plugins/modules interact with the the **_plugin API_**.

![layout settings](https://i.imgur.com/itw4yQp.png)

- **"(sys) Empty"** - Blank module with minimal/base configuration

    ![Empty module](https://i.imgur.com/7P7G8MV.png)
- **"(sys) Demo"** - Demo of the **_plugin API_**
  - shows the **"_life-cycle_"** of a module in form of plugin **handler/methods**
  - visualization of render/update/destroy handlers for current plugin/module instance
  - visualization of other event handlers e.g. "drag&drop", "sort", "lock"

   ![Demo module](https://i.imgur.com/lKbDA55.gif)

***

### Load/Install plugins:
All custom plugins/modules are defined in `plugin.ini`. 

> Like all other *.ini files, you can add a new `plugin.ini` to a custom dir (see `CONF.CUSTOM = conf/` in `config.ini`) to overwrite settings from the default `plugin.ini`. This prevents _GIT_ conflicts inside an *.ini file, when _Pathfinder_ gets updated (e.g. `git pull`).

#### `plugin.ini`:
`MODULES_ENABLED = 1` is a global trigger that enables the _plugin loader_. 

Each custom plugin must be added to the `[PLUGIN.MODULES]` section. Successfully loaded plugins can be activated by users from the "layout settings" popover (see prev images).

***

### Guidelines for development:
- **Good skills in <u>Javascript</u> development.** → Plugins are written as JS [`Class()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)-es [ECMAScript 6 (ES6)].
- **Honor the <u>scope</u>.** - Each plugin has its own *.js file. Stick _close_ to the methods/interface, provided by the **plugin API** to update the UI of your plugin/module. Do not change any JS code outside the scope/file of your plugin!
- **Minimal <u>dependencies</u>.** → Plugins should be written in _vanilla JS_. Even though you can `require`any other JS file/lib from _Pathfinder´s_ core (e.g. _jQuery_,...), it is highly recommended to keep your plugins independent from other scripts. 
- **Plugin "<u>life-cycle</u>".** → Each **instance** of a plugin/module has its own life-cycle. (e.g. Clients with access to 3 maps and one active system per map handles 3 instances of a plugin). 
- **Objects are a <u>reference type</u>.** → All map data send to a plugin/module instance is a reference. Changes(or delete) will affect other plugins and might break _Pathfinder_! You should always (deep) clone data objects before manipulation.
- **Graceful <u>unload/destroy</u> instances.** → Since _Pathfinder_ is a [_SPA_](https://en.wikipedia.org/wiki/Single-page_application), it is important to clean up variables if they are no longer needed! Use the `beforeDestroy()` handler to unload/destroy open dialogs, active tooltips,…
- **<u>Error handling</u>.** → You are responsible for catching _JS_ errors thrown inside a plugin/module instance. You can send UI notifications to users and/or provide alternate code to run in case of unexpected errors…. Uncaught exceptions/errors are handled by _Pathfinder´s_ default error handler → `console.error()`.


|    	| life-cycle 	| plugin handler        	| expected return value                                                                                                                                                                                                             	| trigger                                                                                                                     	|
|----	|------------	|-----------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------	|
| 1. 	| render     	| `render(mapId, data)` 	| root [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) for this instance                                                                                                                                	| system/connection becomes active (e.g. clicked by user)                                                                     	|
| 2. 	| init       	| `init()`              	| `void`                                                                                                                                                                                                                            	| root [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) append to DOM and CSS transition completed 	|
| 3. 	| update     	| `update(data)`        	| new [Promise()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) instance, <br>that becomes resolved by the plugin instance after module was updated (useful for `async` plugin updates) 	| - Current system/connection data has changed<br>- OR triggered after map data was synced (Ajax long polling)                	|
| 4. 	| hide       	| `beforeHide()`        	| `void`                                                                                                                                                                                                                            	| before module becomes hidden by CSS transition                                                                              	|
| 5. 	| destroy    	| `beforeDestroy()`     	| `void`                                                                                                                                                                                                                            	| after module is hidden, before module´s root `HTMLElement` gets removed from DOM                                            	|