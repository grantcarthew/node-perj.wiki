## `perj` JSON Format

JavaScript Object Notation or [JSON](https://www.json.org/) is a lightweight data-interchange format. It serializes JavaScript Objects into strings for network transmission or long term storage.

The `perj` logger converts log arguments into a standard JSON log format and sends the JSON string out to standard out by default.

This document explains the JSON structure used for the `perj` logger and why the format was chosen.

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

As you can see above there are five default top level keys in the JSON object. These keys are required and will be present in every log file. That doesn't mean you have to keep the default string label. You can change every key in `perj` by using the [[Options]] object during logger instantiation.

### `level` Key

The `level` key is used to indicate the level of the message. The default levels are:

| Level | Number | Usage |
| fatal | 



