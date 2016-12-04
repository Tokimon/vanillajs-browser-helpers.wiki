# removeClass(elm, classNames)

Removes one or multiple class names to a DOM Element.

### Parameters
- _`elm`_ (HTMLElement) - DOM Element to remove class names from
- _`classNames`_ (String|Array\<String\>) - Class names to remove
- **returns** (HTMLElement) - Returns element given in `elm`

## Usage

```javascript
import removeClass from 'vanillajs-browser-helpers/removeClass';

// Remove a class
removeClass(element, 'my-class');

// Remove multiple classes
removeClass(element, 'my-class', 'my-second-class', 'my-nth-class');
removeClass(element, ['my-class, my-second-class, my-nth-class']);
```
