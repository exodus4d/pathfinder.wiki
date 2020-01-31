> **Important:** Custom plugins require _Pathfinder_ `≥ v.2.0`!

- [What are "plugins"?](#what-are-plugins)
- [Limitations for plugins](#limitations-for-plugins)
- [Demo](#demo)
- [Load/Install plugins](#loadinstall-plugins)
- [Guidelines for development](#guidelines-for-development)

***

### What are "plugins"?
Plugins are **_extensions_** in form of **_UI modules_** (users can interact with) that provide some _custom features_ which are currently not implemented in _Pathfinder_. 

As of `≥ v.2.0` _Pathfinder_ provides a simple API for plugins where self hosted installations can configure plugins.

Just as the default modules (e.g. "_Signature reader_", "_Route finder_", "_Killboard_",…), custom plugins render its **own** UI module/panel, that relates to the current active **system** or **connection** on the map.

### Limitations for plugins:
- The "plugin system" is still `[BETA]`, the API interface for loading/updating custom plugins might change at **any** time! - Make sure to **test** your plugins after _Pathfinder_ was upgraded.
- At this point custom plugins should not make any backend/ajax calls to _Pathfinder_! All data, a plugin has access to, can be accessed by the **_plugin API_**.

### Demo:
There are two _custom_ plugins/modules available for developers, that can be activated through the "layout settings" popover. They should be used as boilerplate and demonstrate how plugins/modules interact with the the **_plugin API_**.

![layout settings](https://i.imgur.com/itw4yQp.png)

- **(sys) Empty** - Blank module with minimal required configuration
- **(sys) Demo** - **_plugin API_** demonstration. 
  - visualizes the "_life cycle_" of a module in form of called **handle methods**
  - visualizes data update event trigger and renders updated data as JSON
  - visualization for other event notifications e.g. "drag&drop", "sort", "lock" for it

 ![Demo module](https://i.imgur.com/lKbDA55.gif)

### Load/Install plugins:
All custom plugins/modules are defined in `plugin.ini`. 

> Like all other *.ini files, you can add a new `plugin.ini` to a custom dir (see `CONF.CUSTOM = conf/` in `config.ini`) to overwrite settings from the default `plugin.ini`. This prevents _GIT_ conflicts inside an *.ini file, when _Pathfinder_ gets updated (e.g. `git pull`).

#### `plugin.ini`:
`MODULES_ENABLED = 1` is a global trigger that enables the _plugin loader_. 

Each custom plugin must be added to the `[PLUGIN.MODULES]` section. Successfully loaded plugins can be activated by users from the "layout settings" popover (see prev images).

### Guidelines for development:
- **Good skills in _Javascript_ development.** - Plugins are written as JS [`Class`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)es [ECMAScript 6 (ES6)].
- **Honor the _scope_.** - Each plugin has its own *.js file. Stick _close_ to the methods/interface, provided by the **plugin API** to update the UI of your plugin/module. Do not change any JS code outside the scope/file of your plugin!
- **Reduce dependencies.** - Plugins should be written in _vanilla JS_. Even though you could `require`any other JS file/lib from _Pathfinder_ core (e.g. _jQuery_,...) it is highly recommended to keep your plugins independent. 
- **Plugin life-cycle.** Each plugin/module **instance** has it life-cycle.

|    	| life cycle     	| plugin method/handler                      	| expected return value                                                                                                                                                                                                             	| trigger                                                                                                                     	|
|----	|----------------	|--------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------	|
| 1. 	| start render   	| `render(mapId, systemData \| connections)` 	| root [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) for this instance                                                                                                                                	| system\|connection becomes active (e.g. clicked by user)                                                                    	|
| 2. 	| initialization 	| `init()`                                   	| `void`                                                                                                                                                                                                                            	| root [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) append to DOM and CSS transition completed 	|
| 3. 	| update trigger 	| `update(systemData \| connections)`        	| new [Promise()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) instance, <br>that becomes resolved by the plugin instance after module was updated (useful for `async` plugin updates) 	| 1. Current system\|connection data has changed <br>2. OR triggered after map data was synced (Ajax long polling)            	|
| 4. 	| hide module    	| `beforeHide()`                             	| `void`                                                                                                                                                                                                                            	| before module becomes hidden by CSS transition                                                                              	|
| 5. 	| destroy module 	| `beforeDestroy()`                          	| `void`                                                                                                                                                                                                                            	| after module is hidden, before module´s root `HTMLElement` gets removed from DOM                                            	|
