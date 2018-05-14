## Method Signature

### `log.parent`

__Type:__ `Property` Read Only

__Get:__ Returns the parent logger object.

`const parent = log.parent`

__Example:__

```js

const perj = require('perj')
const log = perj.create(options)
const child = log.child({ sessionId: '1234' })
child.parent.info('parent logging here!')

```

## Description



## Examples

Here is a simple example of using the `log.level` property:

```js

const perj = require('perj')
const log = perj.create()

console.log(log.level)
// console output: 'info'

log.info('information')
// stdout: {"level":"info","lvl":30,"time":1526276932034,"msg":"information","data":""}

log.level = 'warn'
// logging level changed to 'warn'

log.info('information')
// no output

```

