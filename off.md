# off([elm, ]eventNames, handler)

Remove a handler from one or more event names on a DOM element.

### Parameters

- _`elm`_ (HTMLElement) - _[default=document]_ DOM Element to remove the event from
- _`eventNames`_ (String|Array\<String\>) - Event names to remove the handler from
- _`handler`_ (Function) - Handler to remove
- **returns** (HTMLElement|NULL) - The DOM element given in `elm`

## Usage

```javascript
import off from 'vanillajs-browser-helpers/off';

// Single event
off(element, 'click', (e) => { /* your already bound handler */ });

// Multiple events
off(element, 'click mouseenter mouseleave', (e) => { /* your already bound handler */ });
```