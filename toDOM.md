## toDOM(html)

Convert HTML into DOM node(s)

### Parameters

- _html_ (String) - HTML string to transform into nodes
- **returns** (Array\<HTMLElement\>) - DOM elements that the HTML represented

### Usage

```javascript
import htmlToDom from 'vanillajs-helpers/htmlToDom';

// Convert to HTML element
const p = htmlToDom('<p><a href="#"><span>Convert to HTML element</span></a></p>');
p.firstChild; // -> <a href="#">..</a>
```