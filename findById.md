# findById(ids)

Find a DOM element with the given ID

### Parameters

- _`ids`_ (String|Array\<String\>) - ID to find the element by
- **returns** (HTMLElement|Array\<HTMLElement\>) - The found element

## Usage

```javascript
import findById from 'vanillajs-browser-helpers/findById';

// Basic
findById('SomeID');

// Multiple ids
findById('SomeID, AnotherID');
findById(['AnotherID', 'AnotherID']);
```
