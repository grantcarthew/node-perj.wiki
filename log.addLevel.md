## Method Signature

### `log.addLevel(levels)`

__Type:__ `Function`

__Parameter:__ [[levels]] Object with one or more key / value pairs.

__Returns:__ `undefined`

__Example:__

```js

const { Perj } = require('perj')
const log = new Perj(options)
log.addLevel({ extreme: 1 })

```

## Description

Use the `log.addLevel` function to add to the existing [[levels]] on the logger object.

See the [[levels]] document for more detail.

## Examples

Adding an `extreme` level to a logger object:

```js

const { Perj } = require('perj')
const log = new Perj()

log.addLevel({ extreme: 1 })

console.dir(log.levels)
/*
{
  fatal: 60,
  error: 50,
  warn: 40,
  info: 30,
  debug: 20,
  trace: 10,
  extreme: 1
}
*/

log.level = 'extreme'
log.extreme('vrooooom....')
// {"level":"extreme","lvl":1,"time":1526278553689,"msg":"vrooooom....","data":""}

```
