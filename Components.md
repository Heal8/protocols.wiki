# Bindings

Bindings are used for binding widgets' states (visibility, text, html, value, checked, etc.) to data selectors (short code snippets) or to expressions (JavaScript methods). Whenever the state of the protocol changes, bindings are reevaluated.

## Expression bindings

The code for the binding evaluation is located in the `expressions.jsx` / `expressions.tsx` file.
The binding type attribute could be **boolean**, **text** or _any other string_. When it's **boolean** or **string** it can be omitted when binding via the `getBoolean` or `getText`. Other methods that can be used in bindings are `getObj` (binding to an object - e.g. to a datasource) and `getFunc` (binding an event to a method).

E.g.

***

_layout-implicit-binding.pug_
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

***

_layout-explicit-binding.pug_
```
.label(data-component-id="mylabel" data-bind="invisible: getBoolean('mylabel.isInvisible')") Label
```
_components/mylabel/meta.json_
```
{
    "bindings": [
        {
            "type": "isInvisible",
            "expression": "..."
        }
    ]
    ...
}
```

**Note:** _Expression bindings are the default bindings and their declarations could be omitted from the `meta.json` file._

E.g.

_layout.pug_
```
.label(data-component-id="mylabel" data-bind="invisible: getBoolean('mylabel.shouldHideLabel')") Label
```
_components/mylabel/expressions.jsx_
```
export default class Mylabel {
    shouldHideLabel() {
        return (this.protocol.clientItems || []).some(x => x.welcome);
    }
}
```

## Data selector bindings

The code for the binding evaluation is located directly in the `meta.json` file.

E.g.

_layout-explicit-binding.pug_
```
.label(data-component-id="mylabel" data-bind="invisible: getBoolean('mylabel.isInvisible')") Label
```

_components/mylabel/meta.json_
```
{
    "bindings": [
        {
            "type": "isInvisible",
            "selector": "((clientItems || []).some(x => x.welcome) || (clientItems || []).some(x => x.medicalFormData))"
        }
    ]
    ...
}
```

# Actions

Actions are used for defining what happens after certain user actions - clicking a button, starting a medical form, completing a medical form, etc.
Action's attributes are:
- **type** - **custom**, **remove**, **startComponent**, **load**, **expression** or **loadReact**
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

### startComponent
The result of this action - the widget that is responsible for a component will be started when the specified event is triggered.

e.g.
```
{
    "actions": [
        {
            "type": "startComponent",
            "component": "[componentId]", // the id of the component to be started
            "event": "complete"
        }
    ]
    ...
}
```

### copy
The result of this action - the result of the action triggered on a certain event will be added to the `clientItems` collections. Usually this action is used when there's no expression handling a particular event.

e.g.
```
{
    "actions": [
        {
            "type": "copy",
            "event": "complete"
        }
    ]
    ...
}
```

### load
The result of this action - start an expression when the protocol loads.

e.g.
```
{
    "actions": [
        {
            "type": "load",
            "expression": "start" // the JavaScript method to start on load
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

### loadReact
The result of this action - A React component will be rendered, using the element having [elementId] as an ID, as a root element.

e.g.
```
{
    "actions": [
        {
            "type": "loadReact",
            "expression": "getComponent", // a JavaScript method in the expressions file that returns an instance of a React component
            "elementId": "myReactRoot" // the id of the element placed in layout.pug that will be used as a root for the React component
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

# Items

Items are special objects that can be added to the clientItems collection by intercepting the respective events (form completion, pages widget finish, etc.) thus triggering specific workflows.

## Item types

### notification

The **notification** item is used for triggering the pattern for reminders to be sent from the server (and added to the serverItems collection) at a specific date and time or having a pattern for recurrence.

```
{
    type: "notification",
    pushNotification?: boolean, // should the client be notified via a push notification (web or native)
    group: string, // unique identifier which could be used for overwriting notifications/reminders of the same group
    data: any, // object used for holding specific reminder data
    date?: Date, // if the reminder should be send at a specific date (one time)
    recurrence?: { // if reminders should be send with a recurrence pattern
        startDate: Date,
        period: string, // heal.client.protocolOperations.consts.[YEAR_PERIOD|MONTH_PERIOD|DAY_PERIOD|HOUR_PERIOD|MINUTE_PERIOD]
        value: number, // the value that should be used for the period. e.g. 5 DAY_PERIOD
        endBy?: Date, // end the recurrence by the end of this date
        endAfter?: number, // end the recurrence after that many occurrences
        skipEvery?: number // skip every X occurrence of this reminder
    }
}
```

If `notification.data` contains a `text` field, it's used for sending the push notification message (if `pushNotification` is true).

If `notification.data` contains a `mail` field, it's used for sending an email when a reminder is triggered.

```
mail: {
    to?: string, // the recipient's email address. If not provided, the email is taken from user's profile.
    subject: string, // the subject of the email
    template: string // the name of the mustache template in the [mail-templates] folder (without the .mustache extension)
}
```

If `notification.data` contains an `sms` field, it's used for sending an SMS message when a reminder is triggered.

```
sms: {
    phoneNumber?: string, // the recipient's phone number. If not provided, the phone number is taken from user's profile.
    message: string // the content of the SMS message that will be sent
}
```

### remove

The **remove** item is used to remove specific client items (by their IDs) from the clientItems collection.

```
{
    type: "remove",
    items: [] // array of the client items' IDs
}
```

### custom

The **custom** item is just a convention for marking an item holding custom data.

```
{
    type: "custom",
    data: {} // custom data object
}
```

### startComponent

The **startComponent** item is used for starting a widget that is responsible for a specific component.

```
{
    "type": "startComponent",
    "component": "[componentId]" // the id of the component to be started
}
```