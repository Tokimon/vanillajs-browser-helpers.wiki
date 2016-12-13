# trigger([elm, ]eventNames[, data])

Trigger one or more events on a DOM element.

### Parameters

- _`elm`_ (HTMLElement) - _[default=document]_ DOM Element to trigger the event on
- _`eventNames`_ (String|Array\<String\>) - Event names to trigger
- _`data`_ (Object) - _[optional]_ Extra data to add to the triggered event
- **returns** (HTMLElement) - The DOM element given in `elm` (or document)

## Usage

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