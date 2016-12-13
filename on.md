# on([elm, ]eventNames, handler)

Bind a handler to one or more event names on a DOM element.

### Parameters

- _`elm`_ (HTMLElement) - _[default=document]_ DOM Element to bind the event to
- _`eventNames`_ (String|Array\<String\>) - Event names to bind the handler to
- _`handler`_ (Function) - Handler to bind
- **returns** (HTMLElement|NULL) - The DOM element given in `elm`

## Usage

```javascript
import on from 'vanillajs-browser-helpers/on';

// Single event
on(element, 'click', (e) => { /* do stuff */ });

// Multiple events
on(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
```