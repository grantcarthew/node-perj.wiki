## Method Signature

### `log.write(text [, logObject])`

__Type:__ `Function`

__Parameter:__ `String` argument with optional `Object` (if [[passThrough]] is enabled).

__Returns:__ `undefined`

__Example:__

```js

const { Perj } = require('perj')
const log = new Perj(options)

log.write('custom log string')
// Standard out: 'custom log string'

```

## Description

The `write` method exposes the loggers write function so you can send your own custom JSON strings to the configured transports or `process.stdout`.

If the [[passThrough]] option is enabled the `write` function will accept a second argument being the log object. See the [[passThrough]] document for more detail.

## Examples

The following example writes 'custom log string' to the configured `write` function. It is important to note that you will need to convert the data into JSON if you want to use this function. This example does not do that.

```js

const { Perj } = require('perj')
const log = new Perj(options)

log.write('custom log string')
// Standard out: 'custom log string'

```
 