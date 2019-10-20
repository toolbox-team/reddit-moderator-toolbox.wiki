This document aims to give a global overview of the toolbox module structure. Refer to the [JSDoc code documentation](https://toolbox-team.github.io/source-docs/) for the most recent and more detailed information.

# Example empty module

```javascript
function exampleModule () {
    const self = new TB.Module('Developer Tools');
    self.shortname = 'DevTools';

    //Default settings
    self.settings['enabled']['default'] = true;

    // True if not specifically set to false here. 
    self.config['betamode'] = false;

    // Example setting
    self.register_setting('thisIsAboolean', { // setting name
        type: 'boolean', // Setting type
        default: false, // The default setting value.
        advanced: false, // If set to true the setting will not show up for the user unless the specifically enabled settings.
        title: 'The title the setting will have for the user',
    });

    // Another example setting
    self.register_setting('thisIsASelector', { // setting name
        type: 'selector', // Setting type
        values: ['value', 'Other value', 'Third value'],
        default: 'value', // The default setting value.
        title: 'This is a selector setting',
    });

    // Module init
    self.init = function () {
        // Access settings
        const booleanSetting = self.setting('thisIsAboolean'),
              selectorSetting = self.setting('thisIsASelector');

        // Module functionality
    }

    // Register the module
    TB.register_module(self);
}

window.addEventListener('TBModuleLoaded', () => {
    exampleModule();
});
```