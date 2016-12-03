# size([elm])

Finds the size of a HTML Element or the window.

### Parameters

- _elm_ (HTMLElement) - [default=viewport] The HTML element (or window) to find the size of
- **returns** (Object) - Object describing the various sizes of an element
  - _.width/.height_ (Number) - The width and height of the element including the border. For the viewport this will represent the width and height of the view area. For window it is the outer size of the window.
  - _.innerWidth/.innerHeight_ (Number) - The width and height of the element without the border. For the viewport this will represent the width and height of the document. For window it is the inner size of the window (viewport area size).
  - _.contentWidth/.contentHeight_ (Number) - The width and height of the content of the element. For window this represents the viewport content size.

## Usage

```javascript
import size from 'vanillajs-helpers/size';

// The viewport size
size();
// or
size(viewport);

// The window size
size(window);

// A HTML element size
size(element);
```