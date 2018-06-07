## Method Signature

### `new Perj(options)`

__Type:__ `Function`

__Parameter:__ `undefined` or an [[Options]] object.

__Returns:__ `Object`

*   A logger object.

__Example:__

```js

const Perj = require('perj')
const log = new Perj(options)

```

## Description

The `new` key word is used to instantiate a logger objects. As you can see above it only takes one options argument in the form of a plain object. This options argument can change the function of the logger or add extra information to the logger output. See the [[Options]] and [[Top Level Properties]] documents for more detail.

## Examples

Following is an example of the [[Options]] object being used to create a logger object. The options are simply being set to their default value on Node.js. This is just to show the syntax:

```js

const Perj = require('perj')

const logOptions = {
  levels: {
    fatal: 60,
    error: 50,
    warn: 40,
    info: 30,
    debug: 20,
    trace: 10
  },
  level: 'info',
  levelKey: 'level',
  levelKeyEnabled: true,
  levelNumberKey: 'lvl',
  levelNumberKeyEnabled: true,
  dateTimeKey: 'time',
  dateTimeFunction: () => Date.now(),
  messageKey: 'msg',
  dataKey: 'data',
  separatorString: ':',
  serializers: false,
  serializeErrorFunction: [serialize-error](https://github.com/grantcarthew/node-perj/blob/master/src/serialize-error.js),
  stringifyFunction: [stringify](https://github.com/grantcarthew/node-perj/blob/master/src/stringify.js),
  passThrough: false,
  write: process.stdout.write.bind(process.stdout)
}

const log = new Perj(logOptions)

```

The following example adds a `name`, `host`, `pid`, and `file` as top level properties to the log entries. These properties do not exist by default because that would require `perj` to import the `os` Node.js module. Node.js modules are not imported to ease the use of `perj` on either Node.js or in the Browser.

```js

const Perj = require('perj')

// Customise the variables below as needed.
const ver = 1 // Log format version
const name = 'QuickStart'
const host = require('os').hostname()
const pid = process.pid
const file = require('path').basename(module.filename)

// Options not supplied will be set to their defaults
const log = new Perj({name, host, pid, file})

log.info('the quick brown fox jumps over the lazy dog')

/*

The following will be sent to the process standard out:

{"level":"info","lvl":30,"ver":1,"name":"QuickStart","host":"Dev","pid":56795,"file":"quick.js","time":1526212446856,"msg":"the quick brown fox jumps over the lazy dog","data":""}

*/

```