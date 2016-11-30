## after(elm, insertElm)

Inserts HTML Element or plain HTML after a given HTML Element

### Parameters

- _elm_ (HTMLElement) - The HTML Element to insert after
- _insertElm_ (String|HTMLElement) - HTML Element or HTML to insert

### Usage

```javascript
import after from 'vanillajs-browser-helpers/after';

// Insert HTML after a HTML Element
after(element, '<p>This is inserted after the element</p>');

//Insert HTML Element after a HTML Element
after(element, document.getElementById('myInsertElement'));
```