## inView(elm[, threshold])

Determines whether the element is in the area of the viewport or not.

### Parameters

- _elm_ (HTMLElement) - HTML element to test
- _threshold_ (Number) - [default=0] The distance to the edge of the viewport before the element is no longer considered visible in the viewport area
- **returns** (Boolean|Object) - If the element is in the viewport area it returns true, otherwise it returns an object with indications of where the element is compared to the viewport area.

### Usage

```javascript
import inView from 'vanillajs-browser-helpers/inView';

// Is in the viewport area
inView(elm) === true; // -> true

// Is not in the viewport area (below).
const viewed = inView(elm);
viewed.aboveView; // -> false
viewed.leftOfView; // -> false
viewed.rightOfView; // -> false
viewed.belowView; // -> true
```