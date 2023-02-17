# Protocol structure

## Main files

- _info.json_: main information about the protocol (name, min Healee required version, etc.)
- _description.[xx].pug_: the html for the protocol description (for the respective "xx" language (e.g. "en", "de", etc.) that appears as info before the patient installs the protocol
- _layout.pug_: the protocol's html
- _templates.pug_: custom Kendo UI item templates used (if used) by the protocol's Kendo UI widgets
- _stylesheet.less_: the protocol's css
- _icon.svg_: the protocol's icon
- _tabIcon.svg_: the protocol's tab icon (if **tabName** is set)

## Folders

- _components_: [components](https://mustache.github.io/) are split as subfolders within the `components` folder. The name of the folder is the id of the component.
- _res_: protocol [resource files](https://github.com/Heal8/protocols/wiki/Resources#resource-files) - images, video files, etc.
- _mail-templates_: [mustache](https://mustache.github.io/) mail templates which could be used by reminders that send emails

### Protocol _info.json_ properties
```
name (required): Protocol's name. Could be localized, e.g.: en: My Protocol, de: Mein Protokoll
minVersion (optional): Min required version of user's Healee (for native apps mainly). Format: YYYY-MM-DD
maxVersion (optional): Max required version of user's Healee (for native apps mainly). Format: YYYY-MM-DD
preloads (optional): Array of strings - the resources that should be loaded before the protocols shows up when opened.
hasProviders (optional): Boolean value indicating whether when installed the protocol should be tied to a list of providers.
canRemove (optional): Boolean value indicating whether the user can uninstall the protocol.
isDefault (optional): Boolean value indicating whether the protocol is installed by default for every user.
tabName (optional): The name of the tab / section (if the protocol is available as part of Healee's main navigation).
tabIndex (optional): The tab's index (then tabName is set).
color (optional): The main protocol's color.
termsLink (optional): Link to the terms & conditions page. If set, the user will be asked for accepting the terms and conditions before installing the protocol.
privacyLink (optional): Link to the privacy policy page. If set, the user will be asked for accepting the privacy policy before installing the protocol.
```

## Component files

Every component encapsulates the default model and the behavior behind protocol widgets used in the protocol's html.

- _meta.json_: the meta information about the component. Supported fields: default, bindings, forms, actions
- _expressions.(jsx|tsx)_: a JavaScript / TypeScript class defining all the expressions used in bindings and actions. The name of the class should be in [pascal case](https://en.wiktionary.org/wiki/Pascal_case) (e.g. MyComponent), while the name of the component's folder should be the same but in [camel case](https://en.wikipedia.org/wiki/Camel_case) (e.g. myComponent).
- _info.json_: main information about the component (supported languages)

### Component _info.json_ properties
```
languages (optional): Array of strings (e.g. [ "en", "de" ]). The list of languages for which this component should be activated / used.
```