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

Bindings are used for binding widgets' states (visibility, text, html, value, checked, etc.) to data selectors (not supported yet) or to expressions (JavaScript methods). Whenever the state of a protocol changes, bindings are reevaluated.



# Actions

Actions are used for defining 

# Expressions