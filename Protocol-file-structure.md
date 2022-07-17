# Protocol structure

## Main files

- _info.json_: main information about the protocol (name, min Healee required version, etc.)
- _description.pug_: the html for the protocol description that appears as info before the patient installs the protocol
- _layout.pug_: the protocol's html
- _templates.pug_: custom Kendo UI item templates used (if used) by the protocol's Kendo UI widgets
- _stylesheet.less_: the protocol's css

### Protocol _info.json_ properties
```
name (required): Protocol's name. Could be localized, e.g.: en: My Protocol, de: Mein Protokoll
icon (required): Protocol's icon.
minVersion (optional): Min required version of user's Healee (for native apps mainly). Format: YYYY-MM-DD
maxVersion (optional): Max required version of user's Healee (for native apps mainly). Format: YYYY-MM-DD
preloads (optional): Array of strings - the resources that should be loaded before the protocols shows up when opened.
hasProviders (optional): Boolean value indicating whether when installed the protocol should be tied to a list of providers.
canRemove (optional): Boolean value indicating whether the user can uninstall the protocol.
isDefault (optional): Boolean value indicating whether the protocol is installed by default for every user.
tabName (optional): The name of the tab / section (if the protocol is available as part of Healee's main navigation).
tabIcon (optional): The tab's icon (when tabName is set).
tabIndex (optional): The tab's index (then tabName is set).
```

## Component files

Every component encapsulates the default model and the behavior behind protocol widgets used in the protocol's html.

- _meta.json_: the meta information about the component. Supported fields: default, bindings, forms, actions
- _expressions.jsx_: a JavaScript class defining all the expressions used in bindings and actions
- _info.json_: main information about the component (supported languages)

### Component _info.json_ properties
```
languages (optional): Array of strings (e.g. [ "en", "de" ]). The list of languages for which this component should be activated / used.
```