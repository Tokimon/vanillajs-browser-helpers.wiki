## removeClass(elm, ...classNames)

Removes one or multiple class names to a HTML Element.

### Parameters
- _elm_ (HTMLElement) - HTML Element to remove class names from
- _classNames_ (String) - Class names to remove (each as an argument)

### Usage

```javascript
import removeClass from 'vanillajs-browser-helpers/removeClass';

// Remove a class
removeClass(element, 'my-class');
// Remove multiple classes
removeClass(element, 'my-class', 'my-second-class', 'my-nth-class');
```