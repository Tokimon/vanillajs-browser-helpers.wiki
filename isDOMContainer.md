# isDOMContainer(obj)

Is the given object a DOM node that can contain child DOM nodes

### Parameters

- _`obj`_ (Object) - The object to check
- **returns** (Boolean) - Is it a DOM container or not.

## Usage

```javascript
import isDOMContainer from 'vanillajs-browser-helpers/isDOMContainer';

isDOMContainer(document.body); // -> True
isDOMContainer(document); // -> False
```
