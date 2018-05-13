## perj `dateTimeFunction` Option

The `dateTimeFunction` option enables you to change the date / time output format.

### Type: `Function`

### Default: `function () { return Date.now() }`

The default will return the [epoch time](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now).

### Valid: `function () { return // valid JSON type }`

The assigned function should take no arguments and return a valid JSON data type. See the [JSON specification](https://www.json.org/) for valid data types. If you are returning a `String` it should be encapsulated within quotes. It probably goes without saying that the returned value from the function should be related to the date and time of the log message.

## Description:

The `dateTimeFunction` option is used to change the value assigned to the [[dateTimeKey]] key in the JSON output. There is a set of [[helper functions|perj.dateTimeFunctions]] you can use to switch from the default epoch time to unix time or iso format.

Here is copy of the [[helper functions|perj.dateTimeFunctions]] in the [perj.js file]():

```js

const dateTimeFunctions = Object.freeze({
  epoch () { return Date.now() },
  unix () { return Math.round(Date.now() / 1000.0) },
  iso () { return '"' + (new Date()).toISOString() + '"' }
})

```

## Example

This example changes the `dateTimeKey` from the default of 'time' to 'dt':

```js

const perj = require('perj')
const log = perj.create({ dateTimeKey: 'dt' })

log.info('You have advanced to the next level!')

/*

Standard out will be:

{"level":"info","lvl":30,"dt":1525643291716,"msg":"You have advanced to the next level!","data":""}

*/
```
