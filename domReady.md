**Methods exported**

- [domReady](#domreadyhandler)
- [domReadyBuilder](#domreadybuilderon-off)

<br><br>

# domReady(handler)

Execute a given function once the document has finished loading.

### Parameters

- _`handler`_ (Function) - Function to execute once the document has finished loading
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

# domReadyBuilder([on])

Build an event binder that will bind event handlers to when the DOM is loaded and ready.
(Used if fx [[eventPlus.on|eventPlus#onelm-eventnames-delegation-handler]] should to be used instead)

### Parameters

- _`on`_ (Function) - _[optional]_ Event binder method (fallback to [[on|on]])
- **returns** (Function) - The `domReady` method using the given `once` method

### Usage

```javascript
import { domReadyBuilder } from 'vanillajs-browser-helpers/domReady';
import { on } from 'vanillajs-browser-helpers/eventPlus';

// No arguments
const domReady = domReadyBuilder();

// Designated event binder method 
const domReady = domReadyBuilder(on);
```