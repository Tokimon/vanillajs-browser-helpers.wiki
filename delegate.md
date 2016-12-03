**Methods exported**

- [delegate](#delegateelm-eventnames-delegation-handler)
- [delegateBuilder](#delegatebuilderon-off)
- [delegateHandler](#delegatehandlerdelegation-handler)

<br><br>

# delegate(elm, eventNames, delegation, handler)

Bind a delegated event handler for one or more event names on a DOM element.

### Parameters

- _`elm`_ (HTMLElement) - DOM element to bind the event to
- _`eventNames`_ (String|Array\<String\>) - Event names to bind the handler to
- _`delegation`_ (String) - CSS Selector that matches the element(s) to delegate the event to 
- _`handler`_ (Function) - Handler to bind to the event
- **returns** (Function) - The actual delegation event handler (so it may be removed again)

### Usage

**Binding**

```javascript
import delegate from 'vanillajs-browser-helpers/delegate';

// Single event
delegate(element, 'click', '.some-element', (e) => { /* do stuff */ });

// Multiple events
delegate(element, 'click mouseenter mouseleave', '.some-element', (e) => { /* do stuff */ });
```

**removing**

The actual bound handler is returned otherwise you cannot unbind the event handler if needed.

```javascript
import delegate from 'vanillajs-browser-helpers/delegate';

// Single event
const handler = (e) => { /* do stuff */ };
const delegateHandler = delegate(element, 'click', '.some-element', handler);

// Won't work!
element.removeEventListener('click', handler, false);

// Works!
element.removeEventListener('click', delegateHandler, false);
```

<br><br>

# delegateBuilder([on])

Build an event binder that will bind event handlers that are triggered only once.
Useful if you want to use other `on` or `off` methods.

### Parameters

- _`on`_ (Function) - _[optional]_ Event binder method (fallback to  [[on|on]])
- **returns** (Function) - The delegate event binder

### Usage

```javascript
import { delegateBuilder } from 'vanillajs-browser-helpers/delegate';

// No arguments
const delegate = delegateBuilder();

// Designated event binder method
const on = (elm, evt, handler) => elm.addEventListener(evt, handler, false); 
const delegate = delegateBuilder(on);
```

<br><br>

# delegateHandler(delegation, handler)

Creates a function that triggers the given handler if the current event target matches the given delegation selector.

### Parameters

- _`delegation`_ (String) - CSS Selector that matches the element to delegate the event to
- _`handler`_ (Function) - Handler to triger if delegation selector match
- **returns** (Function) - The delegate event handler

### Usage

```javascript
import { delegateHandler } from 'vanillajs-browser-helpers/delegate';

const handler = delegateHandler('.some-element', (e) => { /* do stuff */ });
element.addEventListener('click', handler, false);
```