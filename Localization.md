# Localization files

Localization files should be placed in the protocol's root folder and should comply to the following naming convention:
`local.[xx].jsx` (e.g. _local.**en**.jsx_, _local.**de**.jsx_, etc.)

Example (_local.es.jsx_):
```
export default {
    hello: "Hola"
};
```

# Localization in layout #

Localization strings could be used in the layout using [Kendo UI's template syntax](https://docs.telerik.com/kendo-ui/framework/templates/overview).

**`local`** is always the localization object for the user's currently selected language.

Example (_layout.pug_):
```
div #: local.hello #
```

# Localization in expressions #

All localizations are passed as the second argument for each expression's constructor (the first argument being the protocol itself).

E.g.
```
export default class Initial {
    constructor(protocol, locals) {
        this.protocol = protocol;
        this.locals = locals;
    }
...
```

**`locals.current`** could be used for accessing the currently selected language but the other languages could also be accessed through `locals.[xx]` (e.g. `locals.en`, `locals.de`, etc.)