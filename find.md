Methods to select DOM Elements from a selector

**Exported methods**
- [find](#findqueries-elm)
- [findOne](#findonequeries-elm)

**Supported features**
- Wildcards
- Multiple queries
- Automatically chooses the optimal selector method

**Wildcards**
- `:stylesheet` All stylesheets in the DOM
- `:input` All input fields in the DOM (input (excluded those in `:button`), select and textarea)
- `:input-text` All text type inputs (text, email, password, search, url, tel and textarea)
- `:input-date` All date type inputs (date, datetime[-local], month, time and week)
- `:input-number` All number type inputs (number and range)
- `:radio` All radio buttons
- `:checkbox` All checkboxes
- `:button` All buttons (button, submit, reset, image)
- `:comment` All HTML comments
- `:text` All text nodes

<br><br>

# find(queries[, elm])

Takes a selector and determines the correct method to find matching DOM elements in the DOM.

### Parameters

- _`queries`_ (String|Array\<String\>) - CSS query selectors to find elements from
- _`elm`_ (HTMLElement) - _[optional=document]_ The DOM Element from where to start the search
- **returns** (Array<HTMLElement>|HTMLElement|NULL) - The found element(s) or null

### Usage

**Basic usage**

```javascript
import find from 'vanillajs-browser-helpers/find';

// Find all
const elements = find('.some-class');

// Find all starting from given element
const elements = find('.some-class', element);
```

**Multiple queries**

```javascript
import find from 'vanillajs-browser-helpers/find';

const elements = find('.some-class, .another .selector');
const elements = find(['.some-class', '.another .selector']);
```

**Wildcards**

```javascript
import find from 'vanillajs-browser-helpers/find';

// Find all
const checkboxes = find(':checkbox');

// Find all starting from given element
const checkboxes = find(':checkbox', element);
```

<br><br>

# findOne(queries[, elm])

Same as `find`, but only returns the first found element. 

### Parameters

- _`queries`_ (String|Array\<String\>) - CSS query selector to find elements from
- _`elm`_ (HTMLElement) - _[optional=document]_ The DOM Element from where to start the search
- **returns** (HTMLElement|NULL) - The found element(s) or null

### Usage

```javascript
import { findOne } from 'vanillajs-browser-helpers/find';

// Find all
const elements = findOne('.some-class');

// Find all starting from given element
const elements = findOne('.some-class', element);
```

**Multiple queries**

```javascript
import { findOne } from 'vanillajs-browser-helpers/find';

const elements = findOne('.some-class, .another .selector');
const elements = findOne(['.some-class', '.another .selector']);
```

**Wildcards**

```javascript
import { findOne } from 'vanillajs-browser-helpers/find';

// Find all
const checkboxes = findOne(':checkbox');

// Find all starting from given element
const checkboxes = findOne(':checkbox', element);
```