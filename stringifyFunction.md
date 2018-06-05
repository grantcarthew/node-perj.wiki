## perj `stringifyFunction` Option

The `stringifyFunction` option enables you supply a custom stringify function.

### Type: `Function`

### Default: `false`

Setting to a [falsey](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) value will cause `perj` to use an internal copy of [fast-safe-stringify](https://github.com/grantcarthew/node-perj/blob/master/src/stringify.js).

### Valid: `function (value) { return // valid JSON }`

## Description:

The `stringifyFunction` option is used to change the function used to create JSON output.

By exposing this option you have the flexibility of changing the default copy of [fast-safe-stringify](https://github.com/grantcarthew/node-perj/blob/master/src/stringify.js) function to any other stringify function.

__WARNING:__ Changing this options will customize the JSON output from `perj`. It does not change the JavaScript object you have access to if you use the [[passThrough]] option with a custom [[write]] function.

## Example

This example changes the `stringifyFunction` to the [fast-redact](https://www.npmjs.com/package/fast-redact) function:

```js

const { Perj } = require('perj')
const fastRedact = require('fast-redact')
const mockReq = {
  headers: {
    host: 'http://example.com',
    cookie: `secret`,
    referer: `http://wikipedia.com`
  }
}
const stringifyFunction = fastRedact({
  paths: ['headers.cookie', 'headers.referer']
})

const log = new Perj({ stringifyFunction })
log.info(mockReq) 

/*

Standard out will be:

{"level":"info","lvl":30,"time":1525643291716,"msg":"","data":{"headers":{"host":"http://example.com","cookie":"[REDACTED]","referer":"[REDACTED]"}}}

*/
```
