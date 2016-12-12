These methods converts only a limited range of CSS3 selector to a DOM element,
for more advanced selector conversions I suggest looking at libraries like
[emmet](http://emmet.io) or [zen-coding](https://code.google.com/archive/p/zen-coding/).

**Exported methods**

- [create](#createselector)
- [selectorToHTML](#selectortohtmlselector)
- [parseSelector](#parseselectorselector)

**Supported selectors**

- `N`: Element type (eg. 'div')
- `.class`: Class name
- `[attr="value"]`: Attribute with (optional) value

<br><br>


# create(selector)

Creates a DOM element from a given selector

### Parameters

- _`selector`_ (String) - The selector to create the DOM element from
- **returns** (HTMLElement) - The generated DOM element

## Usage

```javascript
import create from 'vanillajs-browser-helpers/create';

create(); // <div></div>
create('span'); // <span></span>
create('.class'); // <div class="class"></div>
create('.class[style="overflow:hidden"]'); // <div class="class" style="overflow:hidden"></div>
```

<br><br>

# selectorToHTML(selector)

Creates a HTML element string from a given selector.

### Parameters

- _`selector`_ (String) - The selector to create the DOM element from
- **returns** (String) - The generated DOM element string

## Usage

```javascript
import { selectorToHTML } from 'vanillajs-browser-helpers/create';

selectorToHTML(); // "<div></div>"
selectorToHTML('span'); // "<span></span>"
selectorToHTML('.class'); // "<div class="class"></div>"
selectorToHTML('.class[style="overflow:hidden"]'); // "<div class="class" style="overflow:hidden"></div>"
```

<br><br>

# parseSelector(selector)

Creates an object describing the given selector parsing.

### Parameters

- _`selector`_ (String) - The selector to create the DOM element from
- **returns** (*SelectorParsing*) - The parsing mapping

**_SelectorParsing_**
- _`tagName`_ (String) - The parsed tag names
- _`attributes`_ (Object) - The parsed attributes in key/value pairs


## Usage

```javascript
import { parseSelector } from 'vanillajs-browser-helpers/create';

parseSelector();
// -> { tagName: 'div', attributes: {} }

parseSelector('span');
// -> { tagName: 'span', attributes: {} }

parseSelector('.class');
// -> { tagName: 'div', attributes: { class: 'class' } }

parseSelector('.class[style="overflow:hidden"]');
// -> { tagName: 'div', attributes: { class: 'class', style: 'overflow:hidden' } }
```
