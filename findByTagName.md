# findByTagName(tags[, elm])

Find elements by given tag name

### Parameters

- _`tags`_ (String|Array\<String\>) - Tag name to find the elements by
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
