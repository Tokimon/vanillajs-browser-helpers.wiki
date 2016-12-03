## scroll([elm])

Finds the current position of a DOM element or window.

### Parameters

- _elm_ (HTMLElement) - [default=viewport] The DOM element (or window) to find the scroll position of
- **returns** (*ScrollData*) - Object describing the position of an element

**ScrollData**
- _x_ (Number) - The distance scrolled from the top.
- _xMax_ (Number) - Max distance to scroll from the top.
- _y_ (Number) - The distance scrolled from the left.
- _yMax_ (Number) - Max distance to scroll from the left.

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