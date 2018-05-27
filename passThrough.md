## perj `passThrough` Option

The `passThrough` option changes the arguments that are passed to the [[write]] function.

### Type: `Boolean`

### Default: `false`

### Valid: `true` or `false`

## Description:

The `passThrough` option causes `perj` to pass both the JSON log string and the object used to create the string to the [[write]] function.

__Note:__ To use this option it is a two step process. Set the `passThrough` option to true, and supply a [[write]] function that accepts two arguments: `function (text, obj) { }`

This can be handy for your [[write]] function if you wish to get the log message metadata such as the `time` or `level`. Without `passThrough` being enabled you would need to `JSON.parse()` the log message to easily retrieve these values. By using `passThrough` you can avoid the extra processing hit of `JSON.parse()`.

This feature is only really useful if you are logging within the application process. If you are using `process.stdout` => `process.stdin` you can not access the log message object.

Lastly, it is important to note that there is a performance hit if you have `passThrough` enabled and call the [[log.child]] function. There is no significant change in the performance of the other log functions.

_Note: The object passed through as the second argument to the [[write]] function has been sanitized. Error objects have been flattened and circular references have been removed._

## Example

This example shows how you can use the `passThrough` option with your own custom [[write]] function:

```js

const { Perj } = require('../perj')
const host = require('os').hostname()
const pid = process.pid
const file = require('path').basename(module.filename)
const name = 'full'
const passThrough = true

const log = new Perj({ name, host, pid, file, passThrough, write })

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
