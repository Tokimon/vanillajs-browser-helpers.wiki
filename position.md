# position([elm])

Finds the current position of a HTML Element or window.

### Parameters

- _`elm`_ (HTMLElement) - _[default=window]_ The HTML element (or window) to find the position of
- **returns** (*PositionData*) - Object describing the position of an element

**_PositionData_**
- _Extends **Position**_ - Relative to the document.
- **_`parent`_** (*Position*) - Postion relative to the offset parent.
- **_`viewport`_** (*Position*) - Position relative to the viewport area.

**_Position_**
- _`top`_ (Number) - The distance from the top.
- _`left`_ (Number) - The distance from the left.
- _`right`_ (Number) - The distance from the right.
- _`bottom`_ (Number) - The distance from the bottom.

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