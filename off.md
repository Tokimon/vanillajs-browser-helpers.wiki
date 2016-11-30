# off(elm, eventNames, handler)

Remove a single or multiple event handlers for one or more event names from a DOM element.

### Parameters

- _elm_ (HTMLElement) - DOM Element to remove the event from
- _eventNames_ (String|Array<String>) - Space separated string of event names to remove the handler from
- _handler_ (Function) - Handler to remove
- **returns** (HTMLElement|NULL) - The DOM element given in `elm`

### Usage

```javascript
import off from 'vanillajs-browser-helpers/off';

// Single event
off(element, 'click', (e) => { /* your already bound handler */ });

// Multiple events
off(element, 'click mouseenter mouseleave', (e) => { /* your already bound handler */ });
```