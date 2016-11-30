## hasClass(elm, classNames[, any])

Does all (or any) of the listed class names exist in the DOM elements list of class names

### Parameters
- _elm_ (HTMLElement) - DOM Element to test
- _classNames_ (String) - Class names to remove (each as an argument)
- **returns** - All/any class name listed were found in the elements list of class names

### Usage

```javascript
import { has as hasClass } from 'vanillajs-helpers/className';

// Has the class
hasClass(element, 'my-class');
// Has all these classes (as comma separated string)
hasClass(element, 'my-class, my-second-class, my-nth-class');
// Has all these classes (as array)
hasClass(element, ['my-class', 'my-second-class', 'my-nth-class']);
```