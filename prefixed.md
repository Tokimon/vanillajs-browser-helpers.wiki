# prefixed(str)

Adds vendor prefixes to a string.

### Parameters

- _`str`_ (String) - The string to add vendor prefixes to
- **returns** (Array\<String\>) - An array of the string with prefixes

### Usage

```javascript
import prefixed from 'vanillajs-browser-helpers/prefixed';

prefixed('matches'); // -> ['webkitMatches', 'mozMatches', 'msMatches', 'oMatches']
```