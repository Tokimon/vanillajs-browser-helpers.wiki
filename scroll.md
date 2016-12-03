## scroll([elm])

Finds the current position of a DOM element or window.

### Parameters

- _elm_ (HTMLElement) - [default=viewport] The DOM element (or window) to find the scroll position of
- **returns** (Object) - Object describing the position of an element
  - _.x_ (Number) - The distance scrolled from the top.
  - _.xMax_ (Number) - Max distance to scroll from the top.
  - _.y_ (Number) - The distance scrolled from the left.
  - _.yMax_ (Number) - Max distance to scroll from the left.

## Usage

```javascript
import scroll from 'vanillajs-browser-helpers/scroll';

// The viewport scroll position
scroll();
// or
scroll(viewport);

// A DOM element scroll position
scroll(element);
```