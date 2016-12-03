# css(elm[, style])

Get/set the styling of a DOM element

### Parameters
- _`elm`_ (HTMLElement) - DOM element to get the style from
- _`style`_ (Object) - _[optional]_ Styling to set on the element
- **returns** {Object} - Current styling on the element

## Usage

```javascript
import css from 'vanillajs-helpers/css';

// Get current styling of an element
const currentStyling = css(element);

// Set new style parameters
// (you can use both css 'dashed-syntax' and 'camelCase' syntax)
const updatedStyling = css(element, {width: '10px', fontSize: '10px', 'line-height': '10px'});

//Get styling of a pseudo (:before/:after) element
const pseudoElementStyling = css(element, ':before');
```