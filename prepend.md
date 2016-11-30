## prepend(elm, insertElm)

Prepend HTML Element or plain HTML to the beginning of a given HTML Element

### Parameters

- _elm_ (HTMLElement) - The HTML Element to prepend into
- _insertElm_ (String|HTMLElement) - HTML Element or String to prepend

### Usage

```javascript
import prepend from 'vanillajs-browser-helpers/prepend';

// Prepend HTML
prepend(element, '<p>This is inserted after the element</p>');

// Prepend HTML Element
prepend(element, document.getElementById('myInsertElement'));
```