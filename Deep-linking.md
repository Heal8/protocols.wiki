# Navigating to a protocol

Users can be navigated to a specific protocol via deep links.

E.g.

`https://[my-healee-domain]/app-request/protocol/[protocol-id]/[component-id]/[parameter]`

Where:
- `protocol-id` is the id of the protocol (e.g. my-protocol)
- `component-id` is the id of the component (e.g. welcome)
- `parameter` is the parameter that will be passed to the `onNavigate` method that is part of the expressions' class for this component

When navigating to a tabbed protocol (protocol which appears as part of Healee's main navigation), `protocol-id` should be prefixed by **tab-**.

E.g.

`https://[my-healee-domain]/app-request/protocol/tab-[protocol-id]/[component-id]/[parameter]`