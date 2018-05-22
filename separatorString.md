## perj `separatorString` Option

The `separatorString` option allows you to customize the string used to separate child top level properties.

### Type: `String`

### Default: `:`

### Valid: Any `String` but keep it short.

## Description:

Document not finished.


## Example

This example :

```js

const perj = require('../perj')
const host = require('os').hostname()
const pid = process.pid
const file = require('path').basename(module.filename)
const name = 'full'
const passThrough = true

const log = perj.create({ name, host, pid, file, passThrough, write })

function write (json, obj) {
  const dt = new Date(obj.time)
  let output = `[${dt.toISOString()}][${obj.level}][${obj.name}](${obj.host}:${obj.pid}:${obj.file}) ${obj.msg}\n`
  output += JSON.stringify(obj.data, null, 2)
  console.log(output)

  // Send the JSON string to a permanent store here.
}

log.info('example text for logging', { foo: 'bar' })

/*

Console output will be:

[2018-05-03T02:46:54.611Z][info][full](Dev:7094:console-full.js) example text for logging
{
  "foo": "bar"
}

*/
```
