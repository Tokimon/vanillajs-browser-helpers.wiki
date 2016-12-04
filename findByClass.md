# findByClass(classNames)

Finds DOM elements with a given class name

### Parameters

- _`classNames`_ (String|Array\<String\>) - Class name to find elements by
- _`elm`_ (HTMLElement) - [default=document] The DOM element to start the search from
- **returns** (Array\<HTMLElement\>) - List of found DOM elements

## Usage

```javascript
import findByTagName from 'vanillajs-browser-helpers/findByTagName';

// Basic
findByTagName('div');

// Multiple tag names
findByTagName('input, textarea');
findByTagName(['input', 'textarea']);

// With context element
findByTagName('div', document.querySelector('.some-element'));
```
