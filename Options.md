The following options can be changed when creating a log object. None of these options are required due to the default values:

| Name                             | Type   | Default                         |
|----------------------------------|--------|---------------------------------|
| [levels](#levels-option)         | Object | Default Levels (see below)      |
| [level](#level-option)           | String | 'info'                          |
| [write](#write-option)           | Object | process.stdout.write            |
| [messageKey](#messageKey-option) | String | 'msg'                           | 
| [dataKey](#dataKey-option)       | String | 'data'                          |

The following keys are reserved and will always be present in log strings. Do not provide these as options when creating the logger unless you are changing the defaults above. Both `lvl` and `time` are not options and will be in the log output:

| Name                             | Type   | Value                                     |
|----------------------------------|--------|-------------------------------------------|
| [level](#level-option)           | String | The level of the log output               |
| [lvl](#levels-option)            | Number | The numeric value of the log level        |
| [time](#write-option)            | Date   | The Date / Time of the log output         |
| [msg](#messageKey-option)        | String | The first string argument of the log call | 
| [data](#dataKey-option)          | String | Objects and extra string arguments        |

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

__Valid:__ Object with keys set to `Number` values.

__Description:__

The `levels` option is used to build the logger level functions. The `Number` value is logged under the `lvl` key.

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
// {"ver":1,"level":"silly","lvl":100,"time":1525495702926,"msg":"This is a very silly log entry","data":""}
// {"ver":1,"level":"crazy","lvl":200,"time":1525495702930,"msg":"This log entry is just looney!","data":""}
// {"ver":1,"level":"nuts","lvl":300,"time":1525495702934,"msg":"And this one is a few screws loose","data":""}

```

## `level` Option

__Type:__ `String`

__Default:__ `info`

__Valid:__ One of the `levels` object key values.

__Description:__

The `level` option is used .

__Example:__

This example :

```js

const jrep = require('j-rep')
const levels = { silly: 100, crazy: 200, nuts: 300 }
const log = jrep.create({ levels })

log.silly('This is a very silly log entry')
log.crazy('This log entry is just looney!')
log.nuts('And this one is a few screws loose')

// Standard out:
// {"ver":1,"level":"silly","lvl":100,"time":1525495702926,"msg":"This is a very silly log entry","data":""}
// {"ver":1,"level":"crazy","lvl":200,"time":1525495702930,"msg":"This log entry is just looney!","data":""}
// {"ver":1,"level":"nuts","lvl":300,"time":1525495702934,"msg":"And this one is a few screws loose","data":""}

```

