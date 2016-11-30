## toggleClass(elm, ...classNames)

Toggles one or multiple class names to a HTML Element.

### Parameters
- _elm_ (HTMLElement) - HTML Element to toggle class names from
- _classNames_ (String) - Class names to remove (each as an argument)

### Usage

```javascript
import toggleClass from 'vanillajs-browser-helpers/toggleClass';

// Remove a class
toggleClass(element, 'my-class');
// Remove multiple classes
toggleClass(element, 'my-class', 'my-second-class', 'my-nth-class');
```