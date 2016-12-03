# before(elm, insertElm)

Inserts HTML Element or plain HTML before a given HTML Element

### Parameters

- _`elm`_ (HTMLElement) - The DOM element to insert `insertElm` before
- _`insertElm`_ (String|HTMLElement) - DOM element or HTML to insert
- **returns** (HTMLElement) - The inserted element

### Usage

```javascript
import before from 'vanillajs-browser-helpers/before';

// Insert HTML before a HTML Element
before(element, '<p>This is inserted after the element</p>');

// Insert HTML Element before a HTML Element
before(element, document.getElementById('myInsertElement'));
```