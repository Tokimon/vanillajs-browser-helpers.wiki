# inDOM(elm)

Is the given DOM node inserted into the DOM

## Parameters

- _`elm`_ (HTMLElement) - The element to check
- **returns** (Boolean) - Is it a DOM node in the DOM or not.

## Usage

```javascript
import inDOM from 'vanillajs-browser-helpers/inDOM';

inDOM(document.body); // -> True
inDOM(document.createElement('div')); // -> False
```
