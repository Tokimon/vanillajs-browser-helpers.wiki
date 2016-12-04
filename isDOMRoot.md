# isDOMRoot(obj)

Is the given object root node of the DOM

### Parameters

- _`obj`_ (Object) - The object to check.
- **returns** (Boolean) - Is the given object root node of the DOM or not.

## Usage

```javascript
import isDOMRoot from 'vanillajs-browser-helpers/isDOMRoot';

// Basic
isDOMRoot(document.body); // -> False
isDOMRoot(document.documentElement); // -> true
```