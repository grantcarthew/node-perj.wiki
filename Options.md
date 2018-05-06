The following options can be changed when creating a log object. None of these options are required due to the default values:

| Name                                     | Type     | Default                         |
|------------------------------------------|----------|---------------------------------|
| [levels](#levels-option)                 | Object   | Default Levels (see below)      |
| [level](#level-option)                   | String   | 'info'                          |
| [levelNumberKey](#levelnumberkey-option) | String   | 'lvl'                           |
| [dateTimeKey](#datetimekey-option)       | String   | 'time'                          |
| [messageKey](#messageKey-option)         | String   | 'msg'                           | 
| [dataKey](#dataKey-option)               | String   | 'data'                          |
| [write](#write-option)                   | Function | process.stdout.write            |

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

const jrep = require('j-rep')
const levels = { silly: 100, crazy: 200, nuts: 300 }
const log = jrep.create({ levels, level: 'silly' })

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

The level number such as `30` for the 'info' level, is output with the log output under the `lvl` key by default.

__Example:__

This example sets the log level to 'error' causing only 'error' and 'fatal' log messages to be output:

```js

const jrep = require('j-rep')
const log = jrep.create({ level: 'error' })

log.info('This message will not be output by the logger.')
log.error('This message will be output by the logger.')
log.fatal('As will this one.')

// Standard out:
// {"level":"error","lvl":50,"time":1525643291716,"msg":"This message will be output by the logger.","data":""}
// {"level":"fatal","lvl":60,"time":1525643291721,"msg":"As will this one.","data":""}

```

