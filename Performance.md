## jrep vs pino

The decision to use a flexible logging API has caused a minor performance hit when compared to [pino](https://github.com/pinojs/pino). In `jrep` you can log any number of strings or objects in any order. This was a design decision from the start to enable flexible content in log entries.

After performing 1,000,000 log operations the `pino` logger ended up being around 10% to 15% faster or around 2 seconds faster. The following was logged for each cycle of the performance test.

```js

log.info('hello world')
log.info({foo: 'bar'})
log.info({foo: 'bar'}, 'hello world')

```

This performance test was carried out with limited configuration on both `jrep` and `pino`. If using risky _unsafe_ and _extreme_ options with `pino` it will be significantly faster than `jrep`.

If you want the fastest logger and you are happy with the API and resulting JSON output from `pino` then look no further.

Here is the complete code used for the performance test:

```js

const jrep = require('./jrep')
const pino = require('pino')
const bench = require('fastbench')
const fs = require('fs')
var dest = fs.createWriteStream('/dev/null')

const jlog = jrep.create({stream: dest})
const plog = pino(dest)

const run = bench([
  function jrep (done) {
    jlog.info('hello world')
    jlog.info({foo: 'bar'})
    jlog.info({foo: 'bar'}, 'hello world')
    setImmediate(done)
  },
  function pino (done) {
    plog.info('hello world')
    plog.info({foo: 'bar'})
    plog.info({foo: 'bar'}, 'hello world')
    setImmediate(done)
  }
], 1000000)

// Run the tests twice
run(run)

// Example output. Values swing greatly between each run.
// jrep*1000000: 17988.165ms
// pino*1000000: 15746.315ms
// jrep*1000000: 17391.911ms
// pino*1000000: 16131.821ms

```
