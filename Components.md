# Kinds

## custom
The **custom** component doesn't have any specific data items or actions associated with it. It's usually used for recording simple data items and thus updating the state of other components.

## medicalForm
The **medicalForm** component can hold one or more Healee medical forms in it. The actions and expressions used in this component could define the behavior of each form after completion. It's typically used by the protocolform widget.

## pages
The **pages** component can specify default data model to be used for recording data in one or several views / screens / pages. It is typically used by the protocolpages widget.

## bookAppointment
The **bookAppointment** component is typically used by the protocolbook widget.

# Bindings

Bindings are used for binding widgets' states (visibility, text, html, value, checked, etc.) to data selectors (**_not supported yet_**) or to expressions (JavaScript methods). Whenever the state of the protocol changes, bindings are reevaluated.

The binding type attribute could be **boolean**, **text** or _any other string_. When it's **boolean** or **string** it can be omitted when binding via `getBoolean` or `getText`

E.g.

_layout.pug_
```
.label(data-component-id="mylabel" data-bind="invisible: getBoolean('mylabel')") Label
```
_components/mylabel/meta.json_
```
{
    "bindings": [
        {
            "type": "boolean",
            "expression": "..."
        }
    ]
    ...
}
```

# Actions

Actions are used for defining 

# Expressions