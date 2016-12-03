# append(elm, insertElm)

Append HTML Element or plain HTML to the end of a given HTML Element

### Parameters

- _`elm`_ (HTMLElement) - The HTML Element to append to
- _`insertElm`_ (String|HTMLElement) - HTML Element or String to append
- **returns** (HTMLElement) - The appended element

### Usage

```javascript
import append from 'vanillajs-browser-helpers/append';

// Append HTML
append(element, '<p>This is inserted after the element</p>');

// Append HTML Element
append(element, document.getElementById('myInsertElement'));
```