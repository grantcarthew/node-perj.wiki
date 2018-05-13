## perj `write` Option

The `write` option enables you to change the default output target of `process.stdout` for Node.js, or `console.log` for the browser, to a custom function.

### Type: `Function`

### Default:

Node: `process.stdout.write.bind(process.stdout)`

Browser: `console.log`

### Valid: `function (text) { // process JSON here }`

The assigned function should take one argument which is the JSON string.

## Description:

The `write` option allows you to intercept the JSON string. To send the JSON log strings to a data store, consider piping standard out to standard in of a transport module. See the [[Transports]] document for more detail. For development purposes this options can be handy to write the JSON string to the console in an attractive way.

See the files in the [examples directory](https://github.com/grantcarthew/node-perj/tree/master/examples) for ideas how you can use the `write` option.

## Example

This example taken from the [node-console-full.js](https://github.com/grantcarthew/node-perj/blob/master/examples/node-console-full.js) file changes the `write` option to display full log message details out to the console:

```js

const perj = require('../perj')
const host = require('os').hostname()
const pid = process.pid
const file = require('path').basename(module.filename)
const name = 'full'

const log = perj.create({ name, write, host, pid, file })

function write (logString) {
  const item = JSON.parse(logString)
  const dt = new Date(item.time)
  let output = `[${dt.toISOString()}][${item.level}][${item.name}](${item.host}:${item.pid}:${item.file}) ${item.msg}\n`
  output += JSON.stringify(item.data, null, 2)
  console.log(output)
}

log.info('example text for logging', { foo: 'bar' })


/*

console output will be:

[2018-05-03T02:46:54.611Z][info][full](Dev:7094:console-full.js) example text for logging
{
  "foo": "bar"
}

*/
```
