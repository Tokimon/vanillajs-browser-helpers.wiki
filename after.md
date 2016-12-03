# after(elm, insertElm)

Inserts HTML Element or plain HTML after a given HTML Element

### Parameters

- _`elm`_ (HTMLElement) - The HTML Element to insert after
- _`insertElm`_ (String|HTMLElement) - HTML Element or HTML to insert
- **returns** (HTMLElement) - The inserted element

### Usage

```javascript
import after from 'vanillajs-browser-helpers/after';

// Insert HTML after a HTML Element
after(element, '<p>This is inserted after the element</p>');

//Insert HTML Element after a HTML Element
after(element, document.getElementById('myInsertElement'));
```