The following options are reserved and will be in every log string. Apart from `lvl`, you may change them if you are not happy with the defaults:

| Name                             | Type   | Default                         |
|----------------------------------|--------|---------------------------------|
| [levels](#levels-option)         | Object | Default Levels (see below)      |
| [level](#level-option)           | String | 'info'                          |
| [write](#write-option)           | Object | process.stdout.write            |
| [messageKey](#messageKey-option) | String | 'msg'                           | 
| [dataKey](#dataKey-option)       | String | 'data'                          |

None of these options are required due to the default values.

## `ver` Option

__Type:__ `Number`

__Default:__ 1

__Valid:__ Any number you would like.

__Description:__

The `ver` option is used to indicate the version of the log format for your own records. If you define a common top level property and in the future change this design, you could increment the version to help you query log data.

It is not a version set by `jrep` apart from the default value. This version number will not change with the releases of new versions of `jrep`.

__Example:__

In this example the `ver` value is changed to 2:

```js

const jrep = require('j-rep')
const log = jrep.create({ ver: 2 })

log.info('Wibbly wobbly timy wimy')

// Standard out:
// {"ver":2,"level":"info","lvl":30,"time":1525494849618,"msg":"Wibbly wobbly timy wimy","data":""}

```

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

