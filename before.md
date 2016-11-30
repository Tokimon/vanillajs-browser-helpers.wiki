## before(elm, insertElm)

Inserts HTML Element or plain HTML before a given HTML Element

### Parameters

- _elm_ (HTMLElement) - The HTML Element to insert `insertElm` before
- _insertElm_ (String|HTMLElement) - HTML Element or HTML to insert

### Usage

```javascript
import before from 'vanillajs-browser-helpers/before';

// Insert HTML before a HTML Element
before(element, '<p>This is inserted after the element</p>');

// Insert HTML Element before a HTML Element
before(element, document.getElementById('myInsertElement'));
```