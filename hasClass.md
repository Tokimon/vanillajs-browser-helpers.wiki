#### Methods exported

- [hasClass](#hasclasselm-classnames-any)
- [hasAnyClass](#hasanyclasselm-classnames)

<br><br>

# hasClass(elm, classNames[, any])

Does all (or any) of the listed class names exist in the DOM elements list of class names

### Parameters
- _`elm`_ (HTMLElement) - DOM Element to test
- _`classNames`_ (String|Array\<String\>) - Class names to check
- _`any`_ (Boolean) - _[optional]_ Test if at least one class name exist
- **returns** - All/any of the class names listed were found in the elements list of class names

### Usage

**Has ALL of the given class names**

```javascript
import hasClass from 'vanillajs-browser-helpers/hasClass';

// Has the class
hasClass(element, 'my-class');

// Has all of these classes (as space separated string)
hasClass(element, 'my-class my-second-class my-nth-class');

// Has all of these classes (as array)
hasClass(element, ['my-class', 'my-second-class', 'my-nth-class']);
```

**Has ANY of the given class names**

```javascript
import hasClass from 'vanillajs-browser-helpers/hasClass';

// Has any of these classes (as space separated string)
hasClass(element, 'my-class my-second-class my-nth-class', true);

// Has any of these classes (as array)
hasClass(element, ['my-class', 'my-second-class', 'my-nth-class'], true);
```

<br><br>

# hasAnyClass(elm, classNames)

Short cut method for `hasClass(elm, classNames, true)`;

### Parameters
- _`elm`_ (HTMLElement) - DOM Element to test
- _`classNames`_ (String) - Class names to remove (each as an argument)
- **returns** - Any of the class names listed were found in the elements list of class names

### Usage

```javascript
import { hasAnyClass } from 'vanillajs-browser-helpers/hasClass';

// Has any of these classes (as space separated string)
hasAnyClass (element, 'my-class my-second-class my-nth-class');

// Has any of these classes (as array)
hasAnyClass (element, ['my-class', 'my-second-class', 'my-nth-class']);
```