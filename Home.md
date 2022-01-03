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