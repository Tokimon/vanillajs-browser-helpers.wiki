# once(elm, eventNames, handler)

Bind a single or multiple single fire event handlers for one or more event names on a DOM element.

### Parameters

- _elm_ (HTMLElement) - DOM Element to bind the event to
- _eventNames_ (String|Array<String>) - Space separated string of event names to bind the handler to
- _handler_ (Function) - Handler to bind
- **returns** (Number) - The number of event listed

### Usage

```javascript
import once from 'vanillajs-browser-helpers/once';

// Single event
once(element, 'click', (e) => { /* do stuff */ });

// Multiple events
once(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
```