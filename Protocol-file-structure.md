# Protocol structure

## Main files

- _info.json_: main information about the protocol (name, min Healee required version, etc.)
- _description.pug_: the html for the protocol description that appears as info before the patient installs the protocol
- _layout.pug_: the protocol's html
- _templates.pug_: custom Kendo UI item templates used (if used) by the protocol's Kendo UI widgets
- _stylesheet.less_: the protocol's css

## Component files

Every component encapsulates the default model and the behavior behind protocol widgets used in the protocol's html.

- _info.json_: main information about the component. Supported fields: kind, languages
- _meta.json_: the meta information about the component. Supported fields: default, bindings, forms, actions
- _expressions.jsx_: a JavaScript class defining all the expressions used in bindings and actions