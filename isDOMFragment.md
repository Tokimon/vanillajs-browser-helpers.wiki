# isDOMFragment(obj)

Is the given object a Document Fragment

### Parameters

- _`obj`_ (Object) - The object to check
- **returns** (Boolean) - Is it a Document Fragment or not.

## Usage

```javascript
import isDOMFragment from 'vanillajs-browser-helpers/isDOMFragment';

isDOMFragment(document.body); // -> False
isDOMFragment(document.createDocumentFragment()); // -> True
```
