**Exported methods**

- [once](#onceelm-eventnames-handler)
- [onceBuilder](#oncebuilderon-off)

<br><br>

# once([elm, ]eventNames, handler)

Bind a single or multiple single fire event handlers for one or more event names on a DOM element.

### Parameters

- _`elm`_ (HTMLElement) - _[default=document]_ DOM Element to bind the event to
- _`eventNames`_ (String|Array\<String\>) - Space separated string of event names to bind the handler to
- _`handler`_ (Function) - Handler to bind
- **returns** (Function) - The actual handler bound to the event, so it can be unbound

## Usage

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
(fx eventPlus [[on|eventPlus#onelm-eventnames-delegation-handler]]/[[off|eventPlus#offelm-eventnames-delegation-handler]])

### Parameters

- _`on`_ (Function) - _[optional]_ Event binder method (fallback to  [[on|on]])
- _`off`_ (Function) - _[optional]_ Event remover method (fallback to  [[off|off]])
- **returns** (Function) - Once event binder

## Usage

```javascript
import { onceBuilder } from 'vanillajs-browser-helpers/once';
import { on, off } from 'vanillajs-browser-helpers/eventPlus';

// No arguments
const once = onceBuilder();

// Designated event binder method
const once = onceBuilder(on);

// Designated event remover method
const once = onceBuilder(null, off);

// Designated event binder and remover methods
const once = onceBuilder(on, off);
```