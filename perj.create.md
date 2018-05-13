## Method Signature

### `perj.create(options)`

__Parameter:__ Null or an [[Options]] object.

__Returns:__ `Object`

*   A logger object.

__Example:__

```js

let log = perj.create(options)

```

## Description



## Examples

As with the quick start above, the following example adds a `name`, `host`, `pid`, and `file` as top level properties to the log entries. These properties do not exist by default because that would require `perj` to import the `os` Node.js module. Node.js modules are not imported to ease the use of `perj` on either Node.js or in the Browser.

```js

const perj = require('perj')

// Customise the variables below as needed.
const name = 'QuickStart'
const host = require('os').hostname()
const pid = process.pid
const file = require('path').basename(module.filename)

// Because the valid options `level` and `stream` are not supplied they are set to the defaults.
const log = perj.create({name, host, pid, file})

log.info('the quick brown fox jumps over the lazy dog')

// The following will be sent to the process standard out
// {"ver":"1","level":"info","lvl":30,"name":"QuickStart","host":"Dev","pid":"5009","file":"example.js","time":1524902250052,"msg":"the quick brown fox jumps over the lazy dog","data":""}

```