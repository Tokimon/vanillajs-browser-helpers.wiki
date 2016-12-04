# viewport([doc])

Get the current viewport element (scrolling element) of the current document.

### Parameters

- _`doc`_ (Document) - [default=document] The document to find the viewport from (DOM element or window can also be used).
- **returns** (HTMLElement) - The viewport element.

## Usage

```javascript
import viewport from 'vanillajs-browser-helpers/viewport';

// Current window
const vp = viewport();

// Specific frame
const iframeVp = viewport(iFrame);
```