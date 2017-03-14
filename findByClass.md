# findByClass(classNames)

Finds DOM elements with a given class name

### Parameters

- _`classNames`_ (String|Array\<String\>) - Class name to find elements by
- _`elm`_ (HTMLElement) - [default=document] The DOM element to start the search from
- **returns** (Array\<HTMLElement\>) - List of found DOM elements

## Usage

```javascript
import findByClass from 'vanillajs-browser-helpers/findByClass';

// Basic
findByClass('.myclass');

// Multiple tag names
findByClass('.myclass, .my2ndclass');
findByClass(['.myclass', '.my2ndclass']);

// With context element
findByClass('.myclass', document.querySelector('.some-element'));
```
