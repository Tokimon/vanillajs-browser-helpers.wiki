# findByName(names)

Find DOM elements with the given name

### Parameters

- _`names`_ (String|Array\<String\>) - Value of name attribute to find the elements by
- **returns** (Array\<HTMLElement\>) - List of found DOM elements

## Usage

```javascript
import findByName from 'vanillajs-browser-helpers/findByName';

// Basic
findByName('some-name');

// Multiple names
findByName('some-name, another');
findByName(['some-name', 'another']);
```
