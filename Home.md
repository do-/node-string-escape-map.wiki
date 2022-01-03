# Description

`string-escape` is a class providing just one method: `escape` all "unsafe" characters in a given string, i. e., replace them with substrings from a predefined mapping.

# Installation

```sh
npm install node-string-escape
```

# Usage

```js
const stringEscape = require ('string-escape')

// initialization
const TSV = new stringEscape ([
  ['\t', '\\t'],
  ['\n', '\\n'],
  [ "'", "''"],
])

/* ...or, if you prefer
 new stringEscape (Object.entries ({
  '\t': '\\t',
  '\n': '\\n',
  "'": "''",
}))
*/

// possible adjustment
TSV.set ('\r', '')

// run time usage
const safeString = TSV.escape (`Don't
you?`)
```
# Details

## Constructor 

The class provided by `string-escape` is derived from [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) and shares its [constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/Map) argument format: if set, it must be an [iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols) of key-value pairs.

Additional restrictions on input are same as for the `set` method (see below).

## Methods

### `set`

The standard [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set) method is overloaded to effectively store char codes to safe substring mapping. So:

* `key` and `value` must be (primitive) `string`s;
* `key` must be a single character string. 

Under the hood, the `key` parameter is subject to [charCodeAt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/charCodeAt).

## `escape`

This method executes the module's main task: replaces all the characters in question with their safe representations

```js
const safeString = MY_ESC.escape (unsafeString)
```

### Parameter

`unsafeString` must be a primitive [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String). 

`null`, `undefined` etc. values cause [assertion errors](https://nodejs.org/dist/latest-v16.x/docs/api/assert.html#class-assertassertionerror). 

Zero length strings are allowed.