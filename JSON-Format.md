## `perj` JSON Format

JavaScript Object Notation or [JSON](https://www.json.org/) is a lightweight data-interchange format. It serializes JavaScript Objects into strings for network transmission or long term storage.

The `perj` logger converts log arguments into a standard JSON log format and sends the JSON string out to standard out by default.

This document explains the JSON structure used for the `perj` logger and why the format was chosen.

* [Default Log Format](#default-log-format)
  * [level Key](#level-key)
  * [lvl Key](#lvl-key)
  * [time Key](#time-key)
  * [msg Key](#msg-key)
  * [data Key](#data-key)
* [Key Suggestions](#key-suggestions)

## Default Log Format

The `perj` package is not designed to be used straight out of the box. In fact it is missing some important standard log values in the output if you use it without customization.

Here is an example of using the `perj` logger with no options supplied:

```js

const perj = require('perj')
const log = perj.create()

log.info('string message', { simple: 'object' })
/*
The following string is sent to standard out:

{"level":"info","lvl":30,"time":1526383932101,"msg":"string message","data":{"simple":"object"}}
*/

```

Here is the above JSON string in an easy format for analysis:

```json

{
   "level":"info",
   "lvl":30,
   "time":1526383932101,
   "msg":"string message",
   "data":{
      "simple":"object"
   }
}

```

As you can see above there are five default top level keys in the JSON object. These keys are required and will be present in every log file. That doesn't mean you have to keep the default string labels for the keys. You can change every key in `perj` by using the [[Options]] object during logger instantiation.

### `level` Key

The `level` key is used to indicate the level of the message. The default levels are:

| Level | Number | Usage |
|-------|--------|-------|
| fatal | 60 | The application can no longer execute. |
| error | 50 | Something critical went wrong. |
| warn  | 40 | Something went wrong. |
| info  | 30 | A normal log event. Useful for following the application process. |
| debug | 20 | Noisy loop messages or debugging information. |
| trace | 10 | Every step the application takes. |

Using the [[level]] option you can control how noisy the logger is by suppressing lower numbered log messages.

Each one of these levels has a corresponding level function such as `log.warn()` that you can call to produce a specific level JSON output.

During creation of the logger object you can change the log levels to any names and numbers you like. See the [[levels]] document for more detail.

See the [[levelKey]] option if you would like to change the name of the key.

### `lvl` Key

The `lvl` key holds the log level corresponding number as you can see from the table above. This number is used internally by `perj` to determine which level log messages should be written out.

Some logging packages only provide a string name of the log level in the log messages. Some logging packages only provide the level number. For the sake of 9 bytes of output, `perj` includes both the level name and number in the JSON output. This will enable you to query the logs for either level or number events.

See the [[levelNumberKey]] option if you would like to change the name of the key.

### `time` Key

The `time` key holds a value representing the date and time the log message was written. By default `perj` uses epoch time or the number of milliseconds elapsed since January 1, 1970 00:00:00 UTC.

This can easily be changed by using the [[dateTimeFunction]] option.

See the [[dateTimeKey]] option if you would like to change the name of the key.

### `msg` Key

The `msg` key holds the first string argument passed into the log function. The first string logic is based on the following:

1. First string argument found such as `log.info('first')`.
1. First Error message found such as `log.error(new Error('first'))`.
1. Whichever of the above is first eg: `log.error('first', new Error('second'))`.

This means the `msg` key will only ever be a string value. Any extra string arguments will be added to the `data` key.

See the [[messageKey]] option if you would like to change the name of the key.

### `data` Key

One of the primary goals of `perj` was to nest extra messages and data under a top level key. The `data` key is that key.

If you supply more than one string as arguments to the log function the extra strings will be nested under the `data` key.

Any object you supply as arguments to the log function will be nested under the `data` key.

If there is more than one item, being either string or object, that needs to be nested under the `data` key, it is nested as an Array.

See the [[dataKey]] option if you would like to change the name of the key.

## Key Suggestions







