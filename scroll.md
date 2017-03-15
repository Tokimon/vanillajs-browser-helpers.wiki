# scroll([elm])

Finds the current position of a DOM element or window.

### Parameters

- _`elm`_ (HTMLElement|window) - [default=viewport] The DOM element (or window) to find the scroll position of
- _`scrollPos`_ (ScrollMoveInfo|Number) - [default=null] Set the scroll position (Only number sets the Y position)
- **returns** (*ScrollData*) - Object describing the position of an element

**_ScrollData_**
- _`x`_ (Number) - The distance scrolled from the top.
- _`xMax`_ (Number) - Max distance to scroll from the top.
- _`y`_ (Number) - The distance scrolled from the left.
- _`yMax`_ (Number) - Max distance to scroll from the left.

**_ScrollMoveInfo_**
- _`x`_ (Number) - Set the scroll X position to this value.
- _`y`_ (Number) - Set the scroll Y position to this value.
- _`byX`_ (Number) - Scroll X axis by this amount (only if `x` is not defined).
- _`byY`_ (Number) - Scroll Y axis by this amount (only if `y` is not defined).

## Usage

```javascript
import scroll from 'vanillajs-browser-helpers/scroll';

// The viewport scroll position
scroll();
// or
scroll(window);

// A DOM element scroll position
scroll(element);

// Set the Y scroll position of the window
scroll(window, 300);

// Scroll down the window by x px
scroll(window, { byY: 50 });

// Scroll X and Y position at the same time
scroll(window, { x: 200, y: 400 });
```