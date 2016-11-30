**Methods exported**

- [domReady](#domready-handler)
- [domReadyBuilder](#domreadybuilderon-off)

<br><br>

# domReady(handler)

Execute a given function once the document has finished loading.

### Parameters

- _handler_ (Function) - Function to execute once the document has finished loading
- **returns** (Function) - The 'once' event handler (so it may be removed again)

### Usage

**Binding**

```javascript
import domReady from 'vanillajs-browser-helpers/domReady';

domReady((e) => { /* do stuff */ });
```

**removing**

The actual bound handler is returned otherwise you cannot unbind the event handler if needed.

```javascript
import domReady from 'vanillajs-browser-helpers/domReady';

const handler = (e) => { /* do stuff */ };
const readyHandler = domReady(handler);

// Won't work!
document.removeEventListener('DOMContentLoaded', handler, false);

// Works!
document.removeEventListener('DOMContentLoaded', readyHandler, false);
```

<br><br>

# domReadyBuilder([on[, off]])

Build an event binder that will bind event handlers to when the DOM is loaded and ready.

### Parameters

- _on_ (Function) - _[optional]_ Event binder method (fallback to [[on|on]])
- _off_ (Function) - _[optional]_ Event remover method (fallback to [[off|off]])
- **returns** (Function) - The `domReady` method using the given `once` method

### Usage

```javascript
import { domReadyBuilder } from 'vanillajs-browser-helpers/domReady';

// No arguments
const domReady = domReadyBuilder();

// Designated event binder method
const on = (elm, evt, handler) => elm.addEventListener(evt, handler, false); 
const domReady = domReadyBuilder(on);

// Designated event remover method
const off = (elm, evt, handler) => elm.removeEventListener(evt, handler, false); 
const domReady = domReadyBuilder(null, off);

// Designated event binder and remover methods
const domReady = domReadyBuilder(on, off);
```