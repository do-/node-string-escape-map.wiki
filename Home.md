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