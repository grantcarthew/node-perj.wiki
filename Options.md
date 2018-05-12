The following options can be changed when creating a log object. None of these options are required due to the default values:

| Name                                          | Type       | Default                         |
|-----------------------------------------------|------------|---------------------------------|
| [levels](#levels-option)                      | Object     | Default Levels (see below)      |
| [level](#level-option)                        | String     | 'info'                          |
| [levelKey](#levelkey-option)                  | String     | 'level'                         |
| [levelNumberKey](#levelnumberkey-option)      | String     | 'lvl'                           |
| [dateTimeKey](#datetimekey-option)            | String     | 'time'                          |
| [dateTimeFunction](#datetimefunction-option)  | Function   | perj.dateTimeFunctions.epoch    |
| [messageKey](#messagekey-option)              | String     | 'msg'                           | 
| [dataKey](#datakey-option)                    | String     | 'data'                          |
| [write](#write-option)                        | Function   | process.stdout.write            |

The following table gives a summary of the levels and when to use them:

| level   | lvl | When to Use                                         |
|---------|-----|-----------------------------------------------------|
| `fatal` | 60  | Stop errors. Process crash.                         |
| `error` | 50  | Processing failed for a known or unknown reason.    |
| `warn`  | 40  | Something went wrong however it is not critical.    |
| `info`  | 30  | Hey Dad? I dug a hole! (see The Castle).            |
| `debug` | 20  | When you need to find out where something happened. |
| `trace` | 10  | When you need to know everything that happens.      |

## `levels` Option

__Type:__ `Object`

__Default:__ 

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

__Valid:__ `Object` with keys set to `Number` values.

__Description:__

The `levels` option object is used to build the logger level functions. The key values, such as 'trace' become the function names. The `Number` value is used in conjunction with the `level` option below.

__Example:__

This example changes the levels significantly:

```js

const perj = require('perj')
const levels = { silly: 100, crazy: 200, nuts: 300 }
const log = perj.create({ levels, level: 'silly' })

log.silly('This is a very silly log entry')
log.crazy('This log entry is just looney!')
log.nuts('And this one is a few screws loose')

// Standard out:
// {"level":"silly","lvl":100,"time":1525495702926,"msg":"This is a very silly log entry","data":""}
// {"level":"crazy","lvl":200,"time":1525495702930,"msg":"This log entry is just looney!","data":""}
// {"level":"nuts","lvl":300,"time":1525495702934,"msg":"And this one is a few screws loose","data":""}

```

## `level` Option

__Type:__ `String`

__Default:__ `info`

__Valid:__ One of the `levels` object key values.

__Description:__

The `level` option is used to determine the logging level. Setting this value to the key with the highest number such as 'fatal' will prevent all log messages except 'fatal' messages. Setting it to the key with lowest number such as 'trace' will cause all log messages to be output. The default value of 'info' will cause the logger to output 'fatal', 'error', 'warn', and 'info' messages. The remaining 'debug' and 'trace' messages will be suppressed.

The level number such as `30` for the 'info' level, is sent with the log output under the `lvl` key by default.

__Example:__

This example sets the log level to 'error' causing only 'error' and 'fatal' log messages to be output:

```js

const perj = require('perj')
const log = perj.create({ level: 'error' })

log.info('This message will not be output by the logger.')
log.error('This message will be output by the logger.')
log.fatal('As will this one.')

// Standard out:
// {"level":"error","lvl":50,"time":1525643291716,"msg":"This message will be output by the logger.","data":""}
// {"level":"fatal","lvl":60,"time":1525643291721,"msg":"As will this one.","data":""}

```

## `levelNumberKey` Option

__Type:__ `String`

__Default:__ `lvl`

__Valid:__ Any `String` value.

__Description:__

The value of the `levelNumberKey` is a reserved key for the log output. It can not be disabled. It holds the number associated with the level of the log message. If you use the statement `log.debug('message')` the `lvl` value in the log output will be set to `20` by default.

This option enables you to change the default `lvl` key string to some other desired string value.

__Example:__

This example sets the `levelNumberKey` to 'levelNo' for log output:

```js

const perj = require('perj')
const log = perj.create({ levelNumberKey: 'levelNo' })

log.info('message')

// Standard out:
// {"level":"info","levelNo":30,"time":1525643291716,"msg":"message","data":""}

```

## `dateTimeKey` Option

__Type:__ `String`

__Default:__ `time`

__Valid:__ Any `String` value.

__Description:__

The value of the `dateTimeKey` is a reserved key for the log output. It can not be disabled. When a log message is output, this key will hold a number representing the milliseconds elapsed between 1 January 1970 00:00:00 UTC and the given date.

See [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getTime) for more detail.

This option enables you to change the default `time` key string to some other desired string value.

__Example:__

This example sets the `dateTimeKey` to 'dateTime' for log output:

```js

const perj = require('perj')
const log = perj.create({ dateTimeKey: 'dateTime' })

log.info('message')

// Standard out:
// {"level":"info","lvl":30,"dateTime":1525643291716,"msg":"message","data":""}

```

## `dateTimeFunction` Option

__Type:__ `Function`

__Default:__ `dateTimeFunctions.epoch` which is a function that returns `Date.now()`

__Valid:__ A function that returns a JSON data number or string.

__Description:__

The `dateTimeFunction` options gives you full control over the date or time format of the JSON output for the `dateTimeKey` value.

To save you having to write the date time functions for epoch time, unix time, and iso string, there is a member of the logger with these functions created for you to use. See [[log.dateTimeFunctions]] for more detail.

This option enables you to change the default `time` value in the JSON log output to any format or value you like.

__Example:__

This example sets the `dateTimeFunction` to produce an ISO string for log output:

```js

const perj = require('perj')
const log = perj.create({ dateTimeFunction: perj.dateTimeFunctions.iso })

log.info('message')

// Standard out:
// {"level":"info","lvl":30,"dateTime":1525643291716,"msg":"message","data":""}

```

## `messageKey` Option

__Type:__ `String`

__Default:__ `msg`

__Valid:__ Any `String` value.

__Description:__

The value of the `messageKey` is a reserved key for the log output. It can not be disabled. When a log message is output the first string value detected as either a string argument or `Error` message will be set on this key.

This option enables you to change the default `msg` key string to some other desired string value.

__Example:__

This example sets the `messageKey` to 'message' for log output:

```js

const perj = require('perj')
const log = perj.create({ messageKey: 'message' })

log.info('some information')

// Standard out:
// {"level":"info","lvl":30,"time":1525643291716,"message":"some information","data":""}

```

## `dataKey` Option

__Type:__ `String`

__Default:__ `data`

__Valid:__ Any `String` value.

__Description:__

The value of the `dataKey` is a reserved key for the log output. It can not be disabled. When a log message is output any objects or extra string arguments will be assigned to this key.

This option enables you to change the default `data` key string to some other desired string value.

__Example:__

This example sets the `dataKey` to 'extra' for log output:

```js

const perj = require('perj')
const log = perj.create({ dataKey: 'extra' })

log.info('message', { foo: 'bar' })

// Standard out:
// {"level":"info","lvl":30,"time":1525643291716,"msg":"message","data":{"foo":"bar"}}

```

## `write` Option

__Type:__ `Function`

__Default:__ `process.stdout.write.bind(process.stdout)`

__Valid:__ Any `Function` that accepts one argument.

__Description:__

By default `perj` will send all log output to the process standard output. This can be changed by setting the `write` option to function. The function must accept one argument which will contain the log output in the form of a JSON string.

See the [write]() document for more details.

__Example:__

This example changes the write option to a function:

```js

const perj = require('perj')

function newWriteFunction (logJson) {
  // Do something with the logJson string.
}

const log = perj.create({ write: newWriteFunction })

log.info('message', { foo: 'bar' })

// The logJson value in the newWriteFunction will be set to the following string:
// {"level":"info","lvl":30,"time":1525643291716,"msg":"message","data":{"foo":"bar"}}

```


