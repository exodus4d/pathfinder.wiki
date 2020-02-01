- [Plugin: Module _"Life-cycle"_](#module-life-cycle)
- [Plugin: DemoModule()](#demomodule)
- [↳ extend from BaseModule()](#plugin-life-cycle)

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
```js
define([                // dependencies for this module
    'module/base',      // abstract `parent` module class definition [required]
    'app/render'        // ... for demo purpose, we load a Render helper object
], (BaseModule, Render) => {
    'use strict';

    /**
     * EmptyModule class
     * -> skeleton for custom module plugins
     * @type {EmptyModule}
     */
    let EmptyModule = class EmptyModule extends BaseModule {
        constructor(config = {}) {
            super(Object.assign({}, new.target.defaultConfig, config));
        }

        /**
         * initial module render method
         * -> implementation is enforced by BaseModule
         * -> must return a single node element
         * @param mapId
         * @param systemData
         * @returns {HTMLElement}
         */
        render(mapId, systemData){
            this._systemData = systemData;

            // ... append your custom module body
            let bodyEl = Object.assign(document.createElement('div'), {
                className: this._config.bodyClassName
            });

            this.moduleElement.append(bodyEl);

            return this.moduleElement;
        }

        /**
         * init module
         */
        init(){
            super.init();
        }

        beforeHide(){
            super.beforeHide();
        }

        beforeDestroy(){
            super.beforeDestroy();
        }

        onSortableEvent(name, e){
            super.onSortableEvent(name, e);
        }
    };

    EmptyModule.isPlugin = true;                            // module is defined as 'plugin'
    EmptyModule.scope = 'system';                           // module scope controls how module gets updated and what type of data is injected
    EmptyModule.sortArea = 'a';                             // default sortable area
    EmptyModule.position = 15;                              // default sort/order position within sortable area
    EmptyModule.label = 'Empty';                            // static module label (e.g. description)

    EmptyModule.defaultConfig = {
        className: 'pf-system-empty-module',                // class for module
        sortTargetAreas: ['a', 'b', 'c'],                   // sortable areas where module can be dragged into
        headline: 'Empty Module',
    };

    return EmptyModule;
});
```

***

### extends BaseModule():
WIP 2