# isDOMElement(obj[, tags])

Is the given object a DOM element node and of a given type

### Parameters

- _`obj`_ (Object) - The object to check
- _`tags`_ (String|Array\<String\>) - [optional] Tag name to match
- **returns** (Boolean) - Is it a DOM element node or not and of the right type.

## Usage

```javascript
import isDOMElement from 'vanillajs-browser-helpers/isDOMElement';

// Basic
isDOMElement(document.body); // -> True
isDOMElement(document.createComment('Comment')); // -> False

// With tag check
isDOMElement(document.body, 'body'); // -> True
isDOMElement(document.createElement('div'), 'body, html'); // -> False
```
