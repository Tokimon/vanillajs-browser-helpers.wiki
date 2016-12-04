# isDOMChildNode(obj)

Is the given object a DOM node the child of a DOM element

## Parameters

- _`obj`_ (Object) - The object to check
- **returns** (Boolean) - Is it a DOM child node or not.

## Usage

```javascript
import isDOMChildNode from 'vanillajs-browser-helpers/isDOMChildNode';

isDOMChildNode(document.body); // -> True
isDOMChildNode(document); // -> False
```
