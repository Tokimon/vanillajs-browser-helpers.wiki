# data(elm, dataName[, value])

Get/set the value of a 'data-' attribute on a given DOM Element

### Parameters

- _elm_ (HTMLElement) - The DOM Element to fetch the data from
- _dataName_ (String) - Name of the 'data-' attribute to handle (eg. id -> data-id)
- _value_ (String|Number) - _[optional]_ Value to insert into the 'data-' attribute
- **returns** {String} - Data found in the 'data-' attribute (or the old value if {value} is defined)

### Usage

**Get value**

```javascript
import data from 'vanillajs-browser-helpers/data';

// Get value of a data attribute
const value = data(element, 'name');

// use camelCase
const value = data(element, 'camelCaseName');

// or dashed
const value = data(element, 'dashed-name');
```

**Set value**

```javascript
import data from 'vanillajs-browser-helpers/data';

// Set value of a data attribute
const oldValue = data(element, 'name', 'value');

// use camelCase
const oldValue = data(element, 'camelCaseName', 'value');

// or dashed
const oldValue = data(element, 'dashed-name', 'value');
```
