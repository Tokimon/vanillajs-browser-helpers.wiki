## append(elm, insertElm)

Append HTML Element or plain HTML to the end of a given HTML Element

### Parameters

- _elm_ (HTMLElement) - The HTML Element to append to
- _insertElm_ (String|HTMLElement) - HTML Element or String to append

### Usage

```javascript
import append from 'vanillajs-browser-helpers/append';

// Append HTML
append(element, '<p>This is inserted after the element</p>');

// Append HTML Element
append(element, document.getElementById('myInsertElement'));
```