## Method Signature

### `dateTimeFunctions`

__Type:__ `Property`

__Returns:__ `Object`

*   A frozen object with three properties; epoch, unix, and iso.

__Example:__

```js

const timeFunction = dateTimeFunctions.iso

```

## Description

The `dateTimeFunctions` property contains an object containing three properties. These properties are set to three simple functions which return the time in different formats.

You can use these functions to help you change the date / time format in the JSON output of the log messages. If you wish you can create your own date / time function. See the [[dateTimeFunction]] document for more detail.

### `dateTimeFunctions.epoch`

This is the default function used by `perj`. It returns the number of milliseconds elapsed since January 1, 1970 00:00:00 Coordinated Universal Time UTC.

### `dateTimeFunctions.unix`

This function returns the number of seconds elapsed since 1 January, 1970 00:00:00 Coordinated Universal Time (UTC).

### `dateTimeFunctions.iso`

This function returns a string in simplified extended ISO format (ISO 8601), which is always 24 or 27 characters long (YYYY-MM-DDTHH:mm:ss.sssZ or ±YYYYYY-MM-DDTHH:mm:ss.sssZ, respectively). The timezone is always zero UTC offset, as denoted by the suffix "Z".

__Note: There is a performance hit when using this time format.__

## Examples

Following is an example of the [[Options]] object being used to create a logger object. The options are simply being set to their default value on Node.js. This is just to show the syntax:

```js

const { Perj, dateTimeFuncitons } = require('perj')

const logOptions = {
  levels: {
    fatal: 60,
    error: 50,
    warn: 40,
    info: 30,
    debug: 20,
    trace: 10
  },
  level: 'info',
  levelKey: 'level',
  levelNumberKey: 'lvl',
  dateTimeKey: 'time',
  dateTimeFunction: dateTimeFunctions.epoch, // <= Change here
  messageKey: 'msg',
  dataKey: 'data',
  passThrough: false,
  write: process.stdout.write.bind(process.stdout)
}

const log = new Perj(logOptions)

```

The following example shows the syntax to change to a custom date / time function.

```js

const { Perj } = require('perj')

function customDateTime () {
  // Your date time format code goes here.
  return your.crazy.time.format
}

// Do not use `()` below or it will call the function rather than assign it.
const log = new Perj({ dateTimeFunction: customDateTime })

```