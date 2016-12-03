# scroll([elm])

Finds the current position of a DOM element or window.

### Parameters

- _`elm`_ (HTMLElement) - [default=viewport] The DOM element (or window) to find the scroll position of
- **returns** (*ScrollData*) - Object describing the position of an element

**_ScrollData_**
- _`x`_ (Number) - The distance scrolled from the top.
- _`xMax`_ (Number) - Max distance to scroll from the top.
- _`y`_ (Number) - The distance scrolled from the left.
- _`yMax`_ (Number) - Max distance to scroll from the left.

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