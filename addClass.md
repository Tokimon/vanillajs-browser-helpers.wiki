# addClass(elm, ...classNames)

Adds one or several class names to a HTML Element.

### Parameters
- _`elm`_ (HTMLElement) - HTML Element to add class names to
- _`classNames`_ (String) - Class names to add (each as an argument)
- **returns** (HTMLElement) - The given value of `elm`

### Usage

```javascript
import addClass from 'vanillajs-browser-helpers/addClass';

// Add a class
addClass(element, 'my-class');

// Add multiple classes
addClass(element, 'my-class', 'my-second-class', 'my-nth-class');
```