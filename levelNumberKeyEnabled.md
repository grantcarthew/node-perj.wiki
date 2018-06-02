## perj `levelNumberKeyEnabled` Option

The `levelNumberKeyEnabled` option turns on the [[levelNumberKey]] in the JSON output.

### Type: `Boolean`

### Default: `true`

### Valid: `true` or `false`

## Description:

The `levelNumberKeyEnabled` option is used to enable or disable the "levelNumber" or `lvl` key in the JSON output. For example, setting the `levelNumberKeyEnabled` option to `false` will produce an output from the logger of:

`{"level":"info","time":1525643291716,"msg":"You have advanced to the next level!","data":""}`

If you set the `levelNumberKeyEnabled` options to 'true' or leave it at the default value, then the output from the logger would look like:

`{"level":"info","lvl":30,"time":1525643291716,"msg":"You have advanced to the next level!","data":""}`

__Warning:__ Do not set both the `levelNumberKeyEnabled` and the [[levelKeyEnabled]] options to `false` or you will not be able to tell at what level the log output was made.

## Example

This example changes the `levelNumberKeyEnabled` from the default value of 'true' to 'false':

```js

const { Perj } = require('perj')
const log = new Perj({ levelNumberKeyEnabled: false })

log.info('You have advanced to the next level!')

/*

Standard out will be:

{"level":"info","time":1525643291716,"msg":"You have advanced to the next level!","data":""}

*/
```
