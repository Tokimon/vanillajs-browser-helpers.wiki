Methods to find a HTML siblings

**Exported methods**

- [siblings](#siblingselm)
- [next](#nextelm)
- [prev](#prevelm)

<br><br>

# siblings(elm)

Get all sibling elements of a given HTML element

### Parameters

- _`elm`_ (HTMLElement) - HTML element to find siblings of
- **returns** (Array\<HTMLElement\>) - Collection of sibling elements

## Usage

```javascript
import siblings from 'vanillajs-browser-helpers/siblings';

const sibs = siblings(element);
```

<br><br>

# next(elm)

Get the next sibling element of a given HTML element

### Parameters

- _`elm`_ (HTMLElement) - HTML element to find siblings of
- **returns** (HTMLElement) - Next sibling elements (or null)

## Usage

```javascript
import { next } from 'vanillajs-browser-helpers/siblings';

const nextSib = next(element);
```

<br><br>

# prev(elm)

Get the previous sibling element of a given HTML element

### Parameters

- _`elm`_ (HTMLElement) - HTML element to find siblings of
- **returns** (HTMLElement) - Previous sibling elements (or null)

## Usage

```javascript
import { prev } from 'vanillajs-browser-helpers/siblings';

const prevSib = prev(element);
```