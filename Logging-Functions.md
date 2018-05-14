## Using the `perj` Logging Functions

Before you can use `perj` to log content to JSON you need to create a logger using the [[perj.create]] method.

```js

const perj = require('perj')
const log = perj.create()

```

Once you have a logger (I like to use the variable name 'log') you can use the logging functions. By default there are 6 logging functions being `fatal`, `error`, `warn`, `info`, `debug`, and `trace`. You don't have to stick with these functions. You can create your own using the [[levels]] option.

Each one of the logging function has a number associated with it. This number is used for filtering purposes.

Here is what the default [[levels]] object looks like with the names and numbers:

```js

{
    fatal: 60,
    error: 50,
    warn: 40,
    info: 30,
    debug: 20,
    trace: 10
}

```

When you create the logger each of these log levels is created as a function. Here is an example using each of the functions and there output:

```js
const perj = require('perj')
const log = perj.create()

log.level = 'trace'

log.fatal('fatal')
log.error('error')
log.warn('warn')
log.info('info')
log.debug('debug')
log.trace('trace')

/*

Standard out will be:

{"level":"fatal","lvl":60,"time":1526272817616,"msg":"fatal","data":""}
{"level":"error","lvl":50,"time":1526272817620,"msg":"error","data":""}
{"level":"warn","lvl":40,"time":1526272817620,"msg":"warn","data":""}
{"level":"info","lvl":30,"time":1526272817621,"msg":"info","data":""}
{"level":"debug","lvl":20,"time":1526272817621,"msg":"debug","data":""}
{"level":"trace","lvl":10,"time":1526272817621,"msg":"trace","data":""}


*/

```

There are a couple of points on interest in the above example. Firstly, the `log.level` was set to 'trace'. If this change was not made the `debug` and `trace` messages would not have been seen. Secondly you will see the output contains the 5 required keys being `level`, `lvl`, `time`, `msg`, and `data`. Both the level name and number are present in every log output.

The [[log.level]] setting is important. If you set `log.level = 'warn'` then you will only see `fatal`, `error`, and `warn` log messages sent to the [[write]] function (process.stdout by default). This allows you to turn down the verbosity of the logging in production and likewise turn it up for development.

Throughout your code you can write `log.info()` statements to help understand the flow of processing when debugging and help trace errors. Use the `log.error()` to report exceptions and the other levels where you see fit.