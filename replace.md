# replace(elm, replacement)

Replace a given DOM element with another DOM element or plain HTML string

### Parameters

- _`elm`_ (HTMLElement) - The DOM element to replace
- _`replacement`_ (HTMLElement|String) - DOM element or plain HTML string to replace `elm`
' **returns** (HTMLElement) - The replaced `elm`

## Usage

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