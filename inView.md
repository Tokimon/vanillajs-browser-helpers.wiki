# inView(elm[, threshold])

Determines whether the element is in the area of the viewport or not.

### Parameters

- _`elm`_ (HTMLElement) - HTML element to test
- _`threshold`_ (Number) - [default=0] The distance to the edge of the viewport before the element is no longer considered visible in the viewport area
- **returns** (Boolean|InViewIndicator) - If the element is in the viewport area it returns true, otherwise it returns an object with indications of where the element is compared to the viewport area.

**InViewIndicator**
- `aboveView` (Boolean) - Is the element above the viewport area
- `belowView` (Boolean) - Is the element below the viewport area
- `leftOfView` (Boolean) -  Is the element to the left of the viewport area
- `rightOfView` (Boolean) - Is the element to the right of the viewport area

### Usage

```javascript
import inView from 'vanillajs-browser-helpers/inView';

// Is in the viewport area
inView(elm) === true; // -> true

// Is not in the viewport area (below).
const viewed = inView(elm);
viewed.aboveView; // -> false
viewed.leftOfView; // -> true
viewed.rightOfView; // -> false
viewed.belowView; // -> true
```