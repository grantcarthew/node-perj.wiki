## Method Signature

### `perj.dateTimeFunctions`

__Type:__ `Property`

__Returns:__ `Object`

*   A frozen object with three properties; epoch, unix, and iso.

__Example:__

```js

const timeFunction = perj.dateTimeFunctions.iso

```

## Description

The `perj.dateTimeFunctions` property contains a frozen object containing three properties. These properties are set to three simple functions which return the time in different formats.

You can use these functions to help you change the date / time format in the JSON output of the log messages. If you wish you can create your own date / time function. See the [[dateTimeFunction]] document for more detail.

### `perj.dateTimeFunctions.epoch`

This is the default func

This functions 

## Examples

Following is an example of the [[Options]] object being used to create a logger object. The options are simply being set to their default value on Node.js. This is just to show the syntax:

```js

const perj = require('perj')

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
  levelNumberKey: 'lvl',
  dateTimeKey: 'time',
  dateTimeFunction: perj.dateTimeFunctions.epoch,
  messageKey: 'msg',
  dataKey: 'data',
  passThrough: false,
  write: process.stdout.write.bind(process.stdout)
}

const log = perj.create(logOptions)

```

The following example adds a `name`, `host`, `pid`, and `file` as top level properties to the log entries. These properties do not exist by default because that would require `perj` to import the `os` Node.js module. Node.js modules are not imported to ease the use of `perj` on either Node.js or in the Browser.

```js

const perj = require('perj')

// Customise the variables below as needed.
const ver = 1 // Log format version
const name = 'QuickStart'
const host = require('os').hostname()
const pid = process.pid
const file = require('path').basename(module.filename)

// Options not supplied will be set to their defaults
const log = perj.create({name, host, pid, file})

log.info('the quick brown fox jumps over the lazy dog')

/*

The following will be sent to the process standard out:

{"level":"info","lvl":30,"ver":1,"name":"QuickStart","host":"Dev","pid":56795,"file":"quick.js","time":1526212446856,"msg":"the quick brown fox jumps over the lazy dog","data":""}

*/

```