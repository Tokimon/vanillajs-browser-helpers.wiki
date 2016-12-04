# isDOMDocument(obj)

Is the given object a DOM document node

### Parameters

- _`obj`_ (Object) - The object to check.
- **returns** (Boolean) - Is it a DOM document node or not

## Usage

```javascript
import isDOMDocument from 'vanillajs-browser-helpers/isDOMDocument';

isDOMDocument(document.body); // -> False
isDOMDocument(document); // -> True
```
