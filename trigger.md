# trigger(elm, eventNames[, data])

Trigger one or more events on a DOM element.

### Parameters

- _elm_ (HTMLElement) - DOM Element to trigger the event on
- _eventNames_ (String|Array\<String\>) - Event names to trigger
- _data_ (Object) - _[optional]_ Extra data to add to the triggered event
- **returns** (HTMLElement|NULL) - The DOM element given in `elm`

### Usage

**Trigger event**

```javascript
import trigger from 'vanillajs-browser-helpers/trigger';

// Single event
trigger(element, 'click');

// Multiple events
trigger(element, 'click mouseenter mouseleave');
```

**Trigger event with data**

```javascript
import trigger from 'vanillajs-browser-helpers/trigger';

// Single event
trigger(element, 'click', { key: 'value' });

// Multiple events
trigger(element, 'click mouseenter mouseleave', { key: 'value' });

// Data can be read on the event object via:
// e.detail
```