# viewport([doc])

Get the current viewport element (scrolling element) of the current document.

### Parameters

- _`doc`_ (Document|Window|HTMLElement) - [default=document] Element to find the viewport element from.
- **returns** (HTMLElement) - The viewport element.

## Usage

```javascript
import viewport from 'vanillajs-browser-helpers/viewport';

// Current window
const vp = viewport();

// Specific frame
const iframeVp = viewport(iFrame);
```