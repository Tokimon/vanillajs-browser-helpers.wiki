# isDOMNode(obj)

Is the given object a DOM node

### Parameters

- _`obj`_ (Object) - The object to check
- **returns** (Boolean) - Is it a DOM node or not.

## Usage

```javascript
import isDOMNode from 'vanillajs-browser-helpers/isDOMNode';

isDOMNode(document.body); // -> True
isDOMNode(document.createComment('Comment')); // -> True
isDOMNode(document); // -> True
isDOMNode({}); // -> False
```
