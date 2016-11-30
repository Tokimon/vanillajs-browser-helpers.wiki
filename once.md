**Methods exported**

- [once](#onceelm-eventnames-handler)
- [onceBuilder](#oncebuilderon-off)

<br><br>

# once(elm, eventNames, handler)

Bind a single or multiple single fire event handlers for one or more event names on a DOM element.

### Parameters

- _elm_ (HTMLElement) - DOM Element to bind the event to
- _eventNames_ (String|Array<String>) - Space separated string of event names to bind the handler to
- _handler_ (Function) - Handler to bind
- **returns** (Function) - The actual handler bound to the event, so it can be unbound

### Usage

**Binding**

```javascript
import once from 'vanillajs-browser-helpers/once';

// Single event
once(element, 'click', (e) => { /* do stuff */ });

// Multiple events
once(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
```

**removing**

The actual bound handler is returned otherwise you cannot unbind the event handler if needed.

```javascript
import once from 'vanillajs-browser-helpers/once';

// Single event
const handler = (e) => { /* do stuff */ };
const onceHandler = once(element, 'click', handler);

// Won't work!
element.removeEventListener('click', handler, false);

// Works!
element.removeEventListener('click', onceHandler, false);
```

<br><br>

# onceBuilder([on[, off]])

Build an event binder that will bind event handlers that are triggered only once.
Useful if you want to use other `on` or `off` methods
(fx [[eventPlus.on|eventPlus#onelm-eventnames-delegation-handler]]/[[eventPlus.off|eventPlus#offelm-eventnames-delegation-handler]])

### Parameters

- _on_ (Function) - _[optional]_ Event binder method (fallback to  [[on|on]])
- _off_ (Function) - _[optional]_ Event remover method (fallback to  [[off|off]])
- **returns** (Function) - Once event binder

### Usage

```javascript
import { onceBuilder } from 'vanillajs-browser-helpers/once';

// No arguments
const once = onceBuilder();

// Designated event binder method
const on = (elm, evt, handler) => elm.addEventListener(evt, handler, false); 
const once = onceBuilder(on);

// Designated event remover method
const off = (elm, evt, handler) => elm.removeEventListener(evt, handler, false); 
const once = onceBuilder(null, off);

// Designated event binder and remover methods
const once = onceBuilder(on, off);
```