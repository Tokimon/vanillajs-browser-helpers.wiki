# isWindow(obj)

Is the given object a Window object

### Parameters

- _`obj`_ (Object) - The object to check.
- **returns** (Boolean) - Is it a Window object or not.

## Usage

```javascript
import isWindow from 'vanillajs-browser-helpers/isWindow';

// Basic
isWindow(window); // -> True
isWindow(document); // -> False

// Testing frames
isWindow(iFrame.contentWindow); // -> true (if loaded)
isWindow(iFrame.contentDocument); // -> false
```