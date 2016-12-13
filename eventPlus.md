Collection of more advanced event binding methods, using an inner cache to keep track of bound events.

**Exported methods**

- [on](#onelm-eventnames-delegation-handler)
- [off](#offelm-eventnames-delegation-handler)
- [getEvents](#geteventselm)
- [eventListId](#eventlistidelm)

**Supported techniques:**

- Binding/unbinding of events
- Delegate event binding/unbinding
- Remove one or all handlers of an event
- Remove all event listeners on an element
- Event namespacing
- Bind multiple events simultaneously

<br>

# on([elm, ]eventNames[, delegation], handler)

Bind event handler for one or more event names (space separated).

### Parameters

- _`elm`_ (HTMLElement) - _[default=document]_ DOM element to bind the event to
- _`eventNames`_ (String|Array\<String\>) - Event names to bind the handler to
- _`delegation`_ (String) - _[optional]_ CSS Selector that matches the element(s) to delegate the event to
- _`handler`_ (Function) - Handler to bind to the event
- **returns** (HTMLElement) - The `elm` DOM element

## Usage

**Basic Binding**

```javascript
import { on } from 'vanillajs-browser-helpers/eventPlus';

// Single event
on(element, 'click', (e) => { /* do stuff */ });

// Multiple events
on(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
on(element, ['click', 'mouseenter', 'mouseleave'], (e) => { /* do stuff */ });
```

**Delegation binding**

```javascript
import { on } from 'vanillajs-browser-helpers/eventPlus';

// Single event
on(element, 'click', '.some-element', (e) => { /* do stuff */ });

// Multiple events
on(element, 'click mouseenter mouseleave', '.some-element', (e) => { /* do stuff */ });
on(element, ['click', 'mouseenter', 'mouseleave'], '.some-element', (e) => { /* do stuff */ });

// Namespaced event
on(element, 'click.name.space', (e) => { /* do stuff */ });
```

<br><br>


# off([elm[, eventNames[, delegation][, handler]]])

Remove events for the given element. If no handler function is defined it removes all handlers for the given events. If no event names has been defined it removes all events bound to the element.

**Note:**  
In order to remove all handlers on the element, all handlers must have been bound via the 'on' method included in this collection, as it relies on the handler caching.

### Parameters

- _`elm`_ (HTMLElement) - _[default=document]_ HTML Element to bind the event to
- _`eventNames`_ (String|Array\<String\>) - _[optional]_ Event names to remove from the DOM element
- _`delegation`_ (String) - _[optional]_ Delegation selector to remove
- _`handler`_ (Function) - _[optional]_ Handler to remove from the event
- **returns** (Number) - The `elm` DOM element

## Usage

**Basic removal**

```javascript
import { off } from 'vanillajs-browser-helpers/eventPlus';

// Single event
off(element, 'click', (e) => { /* do stuff */ });

// Multiple events
off(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
off(element, ['click', 'mouseenter', 'mouseleave'], (e) => { /* do stuff */ });
```

**Remove all handlers**

```javascript
import { off } from 'vanillajs-browser-helpers/eventPlus';

// Single event
off(element, 'click');

// Multiple events
off(element, 'click mouseenter mouseleave');
off(element, ['click', 'mouseenter', 'mouseleave']);
```

**Removing specific delegate handler**

```javascript
import { off } from 'vanillajs-browser-helpers/eventPlus';

// Single event
off(element, 'click', '.my-class a', (e) => { /* do stuff */ });

// Multiple events
off(element, 'click mouseenter mouseleave', '.some-element', (e) => { /* do stuff */ });
off(element, ['click', 'mouseenter', 'mouseleave'], '.some-element', (e) => { /* do stuff */ });
```

**Removing all delegate handlers**

```javascript
// Single event
off(element, 'click', '.some-element');

// Multiple events
off(element, 'click mouseenter mouseleave', '.some-element');
off(element, ['click', 'mouseenter', 'mouseleave'], '.some-element');
```

**Removing all event bindings (including delegates)**

```javascript
import { off } from 'vanillajs-browser-helpers/eventPlus';

off(element);
```

<br><br>


# getEvents(elm)

Find all bound events on a HTML element.

**Note:**  
Only finds all handlers if they have been bound via the 'on' method included in this collection, as it relies on the handler caching.

### Parameters

- _`elm`_ (HTMLElement) - DOM element events are bound to
- **returns** (Object) - Object containing all events bound to the element

## Usage

```javascript
import { getEvents } from 'vanillajs-browser-helpers/eventPlus';

const events = getEvents(element);

/**
would produce something like:
{
  click: {
    handlers: [...]
    delegates: [...]
  }
}
**/
```

<br><br>

# eventListId(elm)

Helper function to get the `eventlistid` from a HTML Element

**Note**  
Event caching uses this id that will be stored in `data-eventlistid` attribute (DOM elements) or a `_eventlistid` property (window/document)

### Parameters

- _`elm`_ (HTMLElement) - DOM element to get the ID from
- **returns** (String) - The elements event binding ID

### Usage

```javascript
import { eventListId } from 'vanillajs-browser-helpers/eventPlus';

const id = eventListId(element);
```