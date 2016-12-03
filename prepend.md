# prepend(elm, insertElm)

Prepend DOM element or plain HTML to the beginning of a given DOM element

### Parameters

- _`elm`_ (HTMLElement) - The DOM element to prepend into
- _`insertElm`_ (String|HTMLElement) - DOM element or String to prepend
- **returns** (HTMLElement) - The inserted element

### Usage

```javascript
import prepend from 'vanillajs-browser-helpers/prepend';

// Prepend HTML
prepend(element, '<p>This is inserted after the element</p>');

// Prepend HTML Element
prepend(element, document.getElementById('myInsertElement'));
```