## Method Signature

### `log.write(text)`

__Type:__ `Function`

__Parameter:__ Single `String` argument.

__Returns:__ `undefined`

__Example:__

```js

const perj = require('perj')
const log = perj.create(options)

log.write('custom log string')
// Standard out: 'custom log string'

```

## Description

The `write` method exposes the loggers write function so you can send your own custom JSON strings to the configured transports or `process.stdout`.

## Examples

The following example writes 'custom log string' to the configured `write` function. It is important to note that you will need to convert the data into JSON if you want to use this function. This example does not do that.

```js

const perj = require('perj')
const log = perj.create(options)

log.write('custom log string')
// Standard out: 'custom log string'

```
 