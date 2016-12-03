# hidden(elm)

Test if a given HTML element is technically hidden ('display:none' or 'visibility: hidden').

### Parameters

- _`elm`_ (HTMLElement) - DOM element to test
- **returns** (Boolean) - Is the element technically hidden or not

### Usage

```javascript
import hidden from 'vanillajs-browser-helpers/hidden';

hidden(element); // -> true
```