# size([elm])

Finds the size of a HTML Element or the window.

### Parameters

- _`elm`_ (HTMLElement) - [default=viewport] The HTML element (or window) to find the size of
- **returns** (*SizeData*) - Object describing the various sizes of an element

**_SizeData_**
- _`width`_ (Number) - The total width of the element (with border etc.)
- _`height`_ (Number) - The total height of the element (with border etc.)
- _`innerWidth`_ (Number) - The width of the elements view area (without border etc.)
- _`innerHeight`_ (Number) - The height of the elements view area (without border etc.)
- _`contentWidth`_ (Number) - The width of content of the element
- _`contentHeight`_ (Number) - The height of content of the element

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