## Method Signature

### `log.stringify(data)`

__Type:__ `Function`

__Parameter:__ Any JavaScript value.

__Returns:__ JSON `String`

__Example:__

```js

const perj = require('perj')
const log = perj.create(options)
const jsonString = log.stringify(process.env)

```

## Description

The `log.stringify` function is a convenience method that exposes the internal `perj` stringify function. This is based on the [fast-safe-stringify](https://www.npmjs.com/package/fast-safe-stringify) package.

To quote from the [fast-safe-stringify](https://www.npmjs.com/package/fast-safe-stringify) page:

> Gracefully handles circular structures instead of throwing.

## Examples

This example shows the use of both the `log.stringify` function and the [[log.write]] function:

```js

const perj = require('perj')
const log = perj.create()

const thing = log.stringify(process.env)
log.write(thing)

/*

You really don't want to see the output of this...

*/

```
