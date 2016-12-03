# replace(elm, replacement)

Replace a given DOM element with another DOM element or plain HTML string

### Parameters

- _elm_ (HTMLElement) - The DOM element to replace
- _replacement_ (HTMLElement|String) - DOM element or plain HTML string to replace `elm`
' **returns** (HTMLElement) - The replaced `elm`

### Usage

```javascript
import replace from 'vanillajs-browser-helpers/replace';

// Replace with HTML element
replace(element, document.querySelector('.replacement'));

// Replace with HTML string
replace(element, '<div class="replacement"></div>');

// Remove element
replace(element, null);
replace(element, '');
```