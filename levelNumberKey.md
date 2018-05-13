## perj `levelNumberKey` Option

The `levelNumberKey` option enables you to change the JSON key used for the level number output.

### Type: `String`

### Default: `lvl`

### Valid: Any `String`.

## Description:

The `levelNumberKey` option is used to change the key used in the output JSON for the level number value. For example, the default `levelNumberKey` of 'lvl' will produce an output from the logger of `{"level": "info", "lvl": 30,...`. If you set the `levelNumberKey` option to 'level_no' then the output from the logger would look like `{"log_level": "info", "level_no": 30,...`.

__Example:__

This example changes the `levelNumberKey` from the default of 'lvl' to 'level_no':

```js

const perj = require('perj')
const log = perj.create({ levelNumberKey: 'level_no' })

log.info('You have advanced to the next level!')

/*

Standard out will be:

{"level":"info","level_no":30,"time":1525643291716,"msg":"You have advanced to the next level!","data":""}

*/
```
