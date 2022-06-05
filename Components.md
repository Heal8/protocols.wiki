# Kinds

## custom
The **custom** component doesn't have any specific data items or actions associated with it. It's usually used for recording simple data items and thus updating the state of other components.

## medicalForm
The **medicalForm** component can hold one or more Healee medical forms in it. The actions and expressions used in this component could define the behavior of each form after completion. It's typically used by the [protocolform](Widgets#protocolform) widget.

## pages
The **pages** component can specify default data model to be used for recording data in one or several views (screens / pages). It is typically used by the [protocolpages](Widgets#protocolpages) widget.

## bookAppointment
The **bookAppointment** component is typically used by the [protocolbook](Widgets#protocolbook) widget.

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

Actions are used for defining what happens after certain user actions - clicking a button, starting a medical form, completing a medical form, etc.
Action's attributes are:
- **type** - **custom**, **remove** or **expression**
- **expression** - the name of the JavaScript method
- **event** - the event that triggers this action. This could vary between widgets. For example the **protocolform** widgets support events **start** and **complete**
- **source** - the source id of the inner component (e.g. one of the used forms) that triggered the event. Currently used only by the **protocolform** widget
- **items** - used only by the **remove** action

## Action types

### custom
The result of this action - the object specified in the **data** attribute will be added to the protocol data.

e.g.
```
{
    "actions": [
        {
            "type": "custom",
            "data": {
                "welcome": true
            }
        }
    ]
    ...
}
```

### remove
The result of this action - the objects of the types specified in the **type** attribute will be removed from the protocol data.

e.g.
```
{
    "actions": [
        {
            "type": "remove",
            "items": [
                "form",
                "notification"
            ]
            ...
        }
    ]
    ...
}
```

### expression
The result of this action - the specified expression (JavaScript method) will be executed.

e.g.
```
{
    "actions": [
        {
            "type": "expression",
            "expression": "start",
            "event": "start"
        }
    ]
    ...
}
```

# Expressions
Expressions are JavaScript methods defined in the default exported class in the _expressions.jsx_ file placed in the component's folder.

The class receives the whole protocol in its constructor.

e.g.
```
export default class MyComponent {
    constructor(protocol) {
        this.protocol = protocol;
    }

    isInvisible() {
        return (this.protocol.clientItems || []).some(x => x.myCustomData);
    }
}
```

Expressions that receive items to be recorded in the clientItems collections could manipulate the items by adding new items or deleting existing items before they got pushed to the server.
For example an expression that is triggered upon medical form completion could add additional items to the items collection.

```
formCompleted(items) {
    return [
        ...items,
        {
            type: "notification",
            pushNotification: true,
            group: "customGroup",
            recurrence: {
                startDate: new Date(),
                period: "Month",
                value: 1
            }
        }
    ];
}
```