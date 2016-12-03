# attr(elm, attrName[, value])

Get/set the value of an attribute on a given HTML Element

### Parameters

- _`elm`_ (HTMLElement) - The HTML Element to fetch the attribute from
- _`attrName`_ (String) - Name of the attribute to handle
- _`value`_ (String|Number) - _[optional]_ Value to insert into the attribute
- **returns** (String) - Data found in the attribute (the old value if `value` is defined)

### Usage

```javascript
import attr from 'vanillajs-browser-helpers/attr';

// Get attribute value
const title = attr(element, 'title');

// Set attribute value
const oldTitle = attr(element, 'title', 'my new title');
```