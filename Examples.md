## How can I use `perj`?

There is an [`examples`](https://github.com/grantcarthew/node-perj/tree/master/examples) directory with files you can use to get you started using `perj`. This directory is not complete and there will be more examples added as they become available.

As a best practice write your own logger that wraps `perj` and exports the root logger object. Here is an example for a Node.js application. This example is just to give you an idea on how you can integrate `perj` into your application:

__logger.js__

```js

const path = require('path')
const { Perj } = require('perj')
const ver = 1
const host = require('os').hostname()
const pid = process.pid
const name = 'app'

module.exports = function newLogger (moduleRef) {
  const file = path.basename(moduleRef.filename)
  return new Perj({ ver, host, pid, name, file })
}

```

Now to use this `logger` module in your application:

__app.js__

```js

const log = require('./logger.js')(module)
log.info('logger created')

// App code here...

```

One of the goals of the `perj` package is 'Designed to be integrated rather than used out of the box (DIY)'. Use `perj` as a lego block and build something spectacular.

