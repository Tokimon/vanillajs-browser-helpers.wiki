## matches(elm, selector)

Determines whether or not a HTML Element matches a given CSS selector

### Parameters

- _elm_ (HTMLElement) - HTML Element to test
- _selector_ - CSS selector `elm` should match
- **returns** (Boolean) - Whether or not `elm` matched the selector

### Usage

```javascript
import matches from 'vanillajs-helpers/matches';

matches(element, '#someId .some-class') // -> true
``` 