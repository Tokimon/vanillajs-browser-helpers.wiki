**Methods exported**

- [delegate](#delegateelm-eventnames-delegation-handler)
- [delegateBuilder](#delegatebuilderon-off)
- [delegateHandler](#delegatehandlerdelegation-handler)

<br><br>

# delegate(elm, eventNames, delegation, handler)

Bind a delegated event handler for one or more event names on a DOM element.

### Parameters

- _elm_ (HTMLElement) - DOM Element to bind the event to
- _eventNames_ (String|Array<String>) - Event names to bind the handler to
- _delegation_ (String) - CSS Selector that matches the element(s) to delegate the event to 
- _handler_ (Function) - Handler to bind to the event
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

# delegateBuilder([on[, off]])

Build an event binder that will bind event handlers that are triggered only once.
Useful if you want to use other `on` or `off` methods.

### Parameters

- _on_ (Function) - _[optional]_ Event binder method (fallback to  [[on|on]])
- _off_ (Function) - _[optional]_ Event remover method (fallback to  [[off|off]])
- **returns** (Function) - The delegate event binder

### Usage

```javascript
import { delegateBuilder } from 'vanillajs-browser-helpers/delegate';

// No arguments
const delegate = delegateBuilder();

// Designated event binder method
const on = (elm, evt, handler) => elm.addEventListener(evt, handler, false); 
const delegate = delegateBuilder(on);

// Designated event remover method
const off = (elm, evt, handler) => elm.removeEventListener(evt, handler, false); 
const delegate = delegateBuilder(null, off);

// Designated event binder and remover methods
const delegate = delegateBuilder(on, off);
```

<br><br>

# delegateHandler(delegation, handler)

Creates a function that triggers the given handler if the current event target matches the given delegation selector.

### Parameters

- _delegation_ (String) - CSS Selector that matches the element to delegate the event to
- _handler_ (Function) - Handler to triger if delegation selector match
- **returns** (Function) - The delegate event handler

### Usage

```javascript
import { delegateHandler } from 'vanillajs-browser-helpers/delegate';

const handler = delegateHandler('.some-element', (e) => { /* do stuff */ });
element.addEventListener('click', handler, false);
```