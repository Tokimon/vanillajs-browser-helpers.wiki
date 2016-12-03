# position([elm])

Finds the current position of a HTML Element or window.

### Parameters

- _`elm`_ (HTMLElement) - [default=window] The HTML element (or window) to find the position of
- **returns** (*PositionData*) - Object describing the position of an element

**PositionData**
- _`top`_ (Number) - The distance from the top relative to the document.
- _`left`_ (Number) - The distance from the left relative to the document.
- _`right`_ (Number) - The distance from the right relative to the document.
- _`bottom`_ (Number) - The distance from the bottom relative to the document.
- **_`parent`_** (*PositionData*) - Postion relative to the offset parent.
- **_`viewport`_** (*PositionData*) - Position relative to the viewport area.

## Usage

**Position of the window**

```javascript
import position from 'vanillajs-browser-helpers/position';

position();
position(window);
```

**Position of a DOM element**

```javascript
import position from 'vanillajs-browser-helpers/position';

const pos = position(element);

// Relative to the document
pos.top;

// Relative to the offset parent
pos.parent.top;

// Relative to the viewport area
pos.viewport.top;
```