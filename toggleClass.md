# toggleClass(elm, classNames[, force])

Toggles one or multiple class names to a DOM Element.

### Parameters
- _elm_ (HTMLElement) - DOM Element to toggle class names from
- _classNames_ (String|Array<String>) - Class names to remove
- _force_ (Boolean) - _[optional]_ Force removal (false) or adding (true)
- **returns** (HTMLElement) - Returns element given in `elm`

### Usage

```javascript
import toggleClass from 'vanillajs-browser-helpers/toggleClass';

// Toggle a class
toggleClass(element, 'my-class');
// Toggle multiple classes (as space separated string)
toggleClass(element, 'my-class my-second-class my-nth-class');
// Toggle multiple classes (as array)
toggleClass(element, ['my-class', 'my-second-class', 'my-nth-class']);

// -- With force = false ---

// Remove a class
toggleClass(element, 'my-class', false);
// Remove multiple classes (as space separated string)
toggleClass(element, 'my-class my-second-class my-nth-class', false);
// Remove multiple classes (as array)
toggleClass(element, ['my-class', 'my-second-class', 'my-nth-class'], false);

// -- With force = true ---

// Add a class
toggleClass(element, 'my-class', true);
// Add multiple classes (as space separated string)
toggleClass(element, 'my-class my-second-class my-nth-class', true);
// Add multiple classes (as array)
toggleClass(element, ['my-class', 'my-second-class', 'my-nth-class'], true);
```