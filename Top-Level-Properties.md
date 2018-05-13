## Adding Top Level Properties

To document the source of JSON logs or add extended information to the logs you can add top level properties. A top level property is a key assigned to the root object within the JSON output.

It is very easy to add top level properties to your log output. Simply supply new key:value pair(s) to the options object when you create the logger. The only restriction is you can't use the key names of valid `perj` [[Options]]. If you do wish to use a reserved name simply nest it.

Here is an example of creating a logger with just the default options and no additional top level properties:

```js

const perj = require('perj')
const log = perj.create()
log.info('hello world', { foo: 'bar' })

/*

JSON result in a readable format:
{
  "level": "info",
  "lvl": 30,
  "time": 1526249898468,
  "msg": "hello world",
  "data": {
    "foo": "bar"
  }
}

*/

```

As you can see from the example above, only the required top level properties of 'level', 'lvl', 'time', 'msg', and 'data' are present.

This example will add a 'module' property to the JSON output:

```js

const perj = require('perj')
const log = perj.create({ module: 'Registration' })
log.info('hello world', { foo: 'bar' })

/*

JSON result in a readable format:
{
  "level": "info",
  "lvl": 30,
  "module": "Registration",
  "time": 1526250202223,
  "msg": "hello world",
  "data": {
    "foo": "bar"
  }
}

*/

```

As you can see above, there is now a 'module' property set to the value of 'Registration'.

You can add multiple top level properties at once. Here is an example adding format version, hostname, process id, file, and name top level properties:


