# off(elm, eventNames[, data])

Trigger one or more events on a DOM element.

### Parameters

- _elm_ (HTMLElement) - DOM Element to trigger the event on
- _eventNames_ (String|Array<String>) - Event names to trigger
- _data_ (Object) - _[optional]_ Extra data to add to the triggered event
- **returns** (HTMLElement|NULL) - The DOM element given in `elm`

### Usage

```javascript
import off from 'vanillajs-browser-helpers/off';

// Single event
off(element, 'click', (e) => { /* your already bound handler */ });

// Multiple events
off(element, 'click mouseenter mouseleave', (e) => { /* your already bound handler */ });
```