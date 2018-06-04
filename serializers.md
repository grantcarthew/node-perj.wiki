## perj `serializers` Option

The `serializers` option allows you to simplify the serialization of complex objects by picking a subset of keys to log.

### Type: `Object`

### Default: `false`

### Valid: An object with `keys` set to `function` values.

Setting to a [falsey](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) value disables the serialization logic branch.

## Description:

If you have a complex object and wish to log some of its properties to your log storage, you will want to simplify it. By passing a properly configured `serializers` object you can offload the simplification process to the `perj` logger.

When you set the `key` in the `serializers` object you need to set it to the name of the complex object you wish to simplify.

The `value` you set for the `key` needs to be a function that will take one argument, the original object, and returns a simplified version of the object. It __should not__ return a JSON string. Simply return a JavaScript object with the keys and values set to the content you wish to log.

Here is an example of the `serializers` object set to a couple of complex object types being `foo` and `bar`:

```js

const serializers = { foo: [Function], bar: [Function] }

```

The `perj` logger detects that you have supplied a `foo` or `bar` object by the logged objects keys. Here is how we could log a `foo` or `bar` object:

```js

log.info({ foo }, { bar }, { some: 'other object' })

```

The result sent to standard output will be an array under the `data` key with a simplified `foo` object, a simplified `bar` object, and the other object.


## Example

This example shows how to use the `serializers` option to simplify the http `request` object:

```js

const express = require('express')
const app = express()
const { Perj } = require('perj')
const log = new Perj({ serializers: { req: reqSerializer } })

function reqSerializer (reqObj) {
  const { method, url, headers, params, query, connection } = reqObj
  const remoteAddress = connection && connection.remoteAddress
  const remotePort = connection && connection.remotePort
  return { method, url, headers, params, query, remoteAddress, remotePort }
}

app.use(function (req, res, next) {
  // Nesting 'req' under a 'req' key to enable the 'reqSerializer' function.
  // Equivalent to log.info({ req: req })
  log.info({ req })
  next()
})

app.get('/', function (req, res) {
  res.send('Hello World!')
})

app.listen(3000, () => {
  log.info('Example app listening on port 3000!')
})

/*

Standard out for the request object:

{"level":"info","lvl":30,"time":1527491425582,"msg":"","data":{"req":{"method":"GET","url":"/","headers":{"host":"192.168.245.2:3000","user-agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:60.0) Gecko/20100101 Firefox/60.0","accept":"text/html,application/xhtml+xml,application/xml;q=0.9,/*;q=0.8","accept-language":"en-US,en;q=0.5","accept-encoding":"gzip, deflate","connection":"keep-alive","upgrade-insecure-requests":"1","pragma":"no-cache","cache-control":"no-cache"}},"params":{},"query":{},"remoteAddress":"::ffff:192.168.245.1","remotePort":59889}}

Same as above in human readable format:

{
  "level": "info",
  "lvl": 30,
  "time": 1527491425582,
  "msg": "",
  "data": {
    "req": {
      "method": "GET",
      "url": "/",
      "headers": {
        "host": "192.168.245.2:3000",
        "user-agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:60.0) Gecko/20100101 Firefox/60.0",
        "accept": "text/html,application/xhtml+xml,application/xml;q=0.9,/*;q=0.8",
        "accept-language": "en-US,en;q=0.5",
        "accept-encoding": "gzip, deflate",
        "connection": "keep-alive",
        "upgrade-insecure-requests": "1",
        "pragma": "no-cache",
        "cache-control": "no-cache"
      }
    },
    "params": {},
    "query": {},
    "remoteAddress": "::ffff:192.168.245.1",
    "remotePort": 59889
  }
}

*/

```