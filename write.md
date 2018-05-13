## perj `write` Option

The `write` option enables you to change the default output target of `process.stdout` for Node.js, or `console.log` for the browser, to a custom transport function.

### Type: `Function`

### Default:

Node: `process.stdout.write.bind(process.stdout)`

Browser: `console.log`

### Valid: `function (text) { // process JSON here }`

The assigned function should take one argument which is the JSON string.

## Description:

The `write` option is used to 

## Example

This example changes the `dateTimeFunction` to show the different results of the three [[helper functions|perj.dateTimeFunctions]]:

```js

const perj = require('perj')
const epochLog = perj.create({ dateTimeFunction: perj.dateTimeFunctions.epoch })
const unixLog = perj.create({ dateTimeFunction: perj.dateTimeFunctions.unix })
const isoLog = perj.create({ dateTimeFunction: perj.dateTimeFunctions.iso })

epochLog.info('epoch time format')
unixLog.info('unix time format')
isoLog.info('iso time format')

/*

Standard out will be:

{"level":"info","lvl":30,"time":1526204540185,"msg":"epoch time format","data":""}
{"level":"info","lvl":30,"time":1526204540,"msg":"unix time format","data":""}
{"level":"info","lvl":30,"time":"2018-05-13T09:42:20.187Z","msg":"iso time format","data":""}

*/
```

The following example uses a custom format function assigned to the `dateTimeFunction` option. It will have a performance hit:

```js

const perj = require('./perj')
const log = perj.create({ dateTimeFunction: myDateFormat })

function myDateFormat () {
  const dt = new Date()
  return '"' + dt.getFullYear() +
  '-' + ('0' + (dt.getMonth() + 1)).slice(-2) +
  '-' + ('0' + dt.getDate()).slice(-2) +
  ' ' + ('0' + dt.getHours()).slice(-2) +
  ':' + ('0' + dt.getMinutes()).slice(-2) +
  ':' + ('0' + dt.getSeconds()).slice(-2) +
  '.' + ('00' + dt.getMilliseconds()).slice(-3) +
  '"'
}

log.info('How\'s this for a format?')

/*

Standard out will be:

{"level":"info","lvl":30,"time":"2018-05-13 20:16:09.786","msg":"How's this for a format?","data":""}

*/

```
