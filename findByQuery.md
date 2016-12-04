# findByQuery(queries[, elm][, first])

Find elements by given CSS selector

### Parameters

- _`queries`_ (String|Array\<String\>) - CSS selector to find the elements by
- _`elm`_ (HTMLElement) - [default=document] The DOM element to start the search from
- _`first`_ (Boolean) - Return only the first found element
- **returns** ({HTMLElement|Array<HTMLElement>) - List of found DOM elements

## Usage

**Finding all occurrences**

```javascript
import findByQuery from 'vanillajs-browser-helpers/findByQuery';

// Basic
findByQuery('div.some-element');

// Multiple queries
findByQuery('div.some-element, .some-input[type="text"]');
findByQuery(['div.some-element', '.some-input[type="text"]']);

// With context element
findByQuery('.some-input[type="text"]', findByQuery('.some-element')[0]);
```

**Finding only first occurrence**

```javascript
import findByQuery from 'vanillajs-browser-helpers/findByQuery';

// Basic
findByQuery('div.some-element', true);

// Multiple queries
findByQuery('div.some-element, .some-input[type="text"]', true);
findByQuery(['div.some-element', '.some-input[type="text"]'], true);

// With context element
findByQuery('.some-input[type="text"]', findByQuery('.some-element', true), true);
```
