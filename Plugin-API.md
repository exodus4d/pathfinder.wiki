- [Plugin: Module _"Life-cycle"_](#module-life-cycle)
- [Plugin: DemoModule()](#demomodule)
  - [extends BaseModule()](#plugin-life-cycle)

***

### Module _"Life-cycle"_:

![Plugin life-cycle](https://i.imgur.com/ngWqMiM.png)

|    	| state 	| plugin handler        	| expected return value                                                                                                                                                                                                             	| trigger                                                                                                                     	|
|----	|------------	|-----------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------	|
| 1. 	| render     	| `render(mapId,data)` 	| root [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) for this instance                                                                                                                                	| system/connection becomes active (e.g. clicked by user)                                                                     	|
| 2. 	| init       	| `init()`              	| `void`                                                                                                                                                                                                                            	| root [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) append to DOM and CSS transition completed 	|
| 3. 	| update     	| `update(data)`        	| new [Promise()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) instance, <br>that becomes resolved by the plugin instance after module was updated (useful for `async` plugin updates) 	| - Current system/connection data has changed<br>- OR triggered after map data was synced (Ajax long polling)                	|
| 4. 	| hide       	| `beforeHide()`        	| `void`                                                                                                                                                                                                                            	| before module becomes hidden by CSS transition                                                                              	|
| 5. 	| destroy    	| `beforeDestroy()`     	| `void`                                                                                                                                                                                                                            	| after module is hidden, before module´s root `HTMLElement` gets removed from DOM                                            	|

***

### DemoModule():
WIP 1

***

### extends BaseModule():
WIP 2