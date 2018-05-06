The following options can be changed when creating a log object. None of these options are required due to the default values:

| Name                                     | Type     | Default                         |
|------------------------------------------|----------|---------------------------------|
| [levels](#levels-option)                 | Object   | Default Levels (see below)      |
| [level](#level-option)                   | String   | 'info'                          |
| [levelNumberKey](#levelnumberkey-option) | String   | 'lvl'                           |
| [dateTimeKey](#datetimekey-option)           | String   | 'time'                          |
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

