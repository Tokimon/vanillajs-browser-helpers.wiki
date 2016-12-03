# size([elm])

Finds the size of a HTML Element or the window.

### Parameters

- _elm_ (HTMLElement) - [default=viewport] The HTML element (or window) to find the size of
- **returns** (*ScrollData*) - Object describing the various sizes of an element

**_ScrollData_**
- _width_ (Number) - The total width of the element (with border etc.)
- _height_ (Number) - The total height of the element (with border etc.)
- _innerWidth_ (Number) - The width of the elements view area (without border etc.)
- _innerHeight_ (Number) - The height of the elements view area (without border etc.)
- _contentWidth_ (Number) - The width of content of the element
- _contentHeight_ (Number) - The height of content of the element

## Usage

```javascript
import size from 'vanillajs-browser-helpers/size';

// The viewport size
size();
// or
size(viewport);

// The window size
size(window);

// A HTML element size
size(element);
```