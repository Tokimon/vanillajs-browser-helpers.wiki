# off(elm, eventNames, handler)

Remove a handler from one or more event names on a DOM element.

### Parameters

- _elm_ (HTMLElement) - DOM Element to remove the event from
- _eventNames_ (String|Array\<String\>) - Event names to remove the handler from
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