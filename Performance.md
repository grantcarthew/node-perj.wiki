## `perj` Performance and Benchmark Tests

One of the goals of `perj` was to ensure the logger worked as fast as possible. This document gives a rundown on the benchmarking process.

* [`perj` vs `pino`](#perj-vs-pino)
* [Benchmark Operations](#benchmark-operations)
* [Benchmark Results](#benchmark-results)
* [Run The Test](#run-the-test)

## `perj` vs `pino`

_To start with it is worth noting that `perj` is designed to be used as a building block and cross platform out of the box. In comparison [pino](https://github.com/pinojs/pino) is a fully mature feature rich Node.js logger. You should really check it out._

Testing the performance of `perj` has been a simple process thanks to the logging benchmark being set by [pino](https://github.com/pinojs/pino). By running benchmarks that compare `perj` to `pino` we can see if `perj` can stand up to the tried and true standard.

If you review the primary goals of the `perj` logger you will see that `Fast` is not on the top of the list. It is still a goal of this package however not at the expense of the API or browser support. With `perj` you can log any number of strings or objects in any order. This was a design decision from the start to enable rich content in log entries. Also, `perj` can be used in the browser as well as it can be used in Node.js.

When logging `Error` objects with `perj`, the error object is [[serialized|serializeErrorFunction]] recursively looking for any extra data added to the object. This was also a design decision with the knowledge that logging `Error` objects would be slow compared to `pino`. Keeping in mind that exceptions should be at a minimum, priority on error content trumped performance. You can change this serialization function using the [[serializeErrorFunction]] option.

It is worth noting that `pino` has an advanced option being [extreme mode](https://getpino.io/#/docs/extreme). If you enable this option, `pino` will out perform `perj`. Checkout the [`pino` benchmarks](https://getpino.io/#/?id=benchmarks) for more detail.

## Benchmark Operations

To determine the performance of `perj`, a [benchmark file](/grantcarthew/node-perj/blob/master/benchmarks/benchmark-compare.js) performs different logging operations. The benchmark jobs are also performed against `pino` as a comparison.

For the benchmark tests, both logging packages are configured to have a similar payload when logging a simple message.

```js

log.info('hello world')

/*

perj will log the following for the benchmark tests:
{"level":30,"pid":238226,"hostname":"dev","v":1,"time":1528345978602,"msg":"hello world","data":""}

pino will log the following for the benchmark tests:
{"level":30,"time":1526111032989,"msg":"hello world","pid":239309,"hostname":"Dev","v":1}

*/

```

## Benchmark Results

Prior to `pino` v5, `perj` was faster in most of the benchmarks. With the release of `pino` v5 and the addition of the [[notation copy module|JSON Serialization]] in `perj`, the performance has dropped. As stated above, performance is not the primary goal of `perj` so this is to be expected.

### Environment

* Lenovo P50 running a Debian 9 virtual machine
* Node.js v10.9.0
* `perj` v3.0.1
* `pino` v5.3.0

### Results

```sh

================================================================================
 perj vs pino Benchmark
================================================================================
NOTE: pino is not using extreme mode.
perj Common Log Operations x 43,592 ops/sec ±1.73% (83 runs sampled)
pino Common Log Operations x 55,642 ops/sec ±2.17% (84 runs sampled)
perj Single String Message x 606,511 ops/sec ±2.15% (85 runs sampled)
pino Single String Message x 559,995 ops/sec ±1.74% (84 runs sampled)
perj Single Long String x 19,050 ops/sec ±2.48% (81 runs sampled)
pino Single Long String x 4,289 ops/sec ±0.78% (90 runs sampled)
perj Flat Object Data x 338,647 ops/sec ±2.89% (84 runs sampled)
pino Flat Object Data x 391,122 ops/sec ±4.02% (79 runs sampled)
perj Simple Object Data x 144,780 ops/sec ±3.61% (79 runs sampled)
pino Simple Object Data x 207,604 ops/sec ±1.96% (84 runs sampled)
perj Complex Object Data x 54,039 ops/sec ±0.86% (90 runs sampled)
pino Complex Object Data x 69,433 ops/sec ±0.71% (84 runs sampled)
perj Deep Object Data x 8,652 ops/sec ±2.01% (87 runs sampled)
pino Deep Object Data x 13,235 ops/sec ±0.85% (87 runs sampled)
perj Single String And Object Data x 355,919 ops/sec ±3.55% (84 runs sampled)
pino Single String And Object Data x 350,353 ops/sec ±1.62% (81 runs sampled)
perj Logging Error Objects x 31,511 ops/sec ±1.78% (86 runs sampled)
pino Logging Error Objects x 41,397 ops/sec ±1.84% (87 runs sampled)
perj Create Single Child x 141,852 ops/sec ±1.37% (88 runs sampled)
pino Create Single Child x 263,959 ops/sec ±1.72% (85 runs sampled)
perj Create Two Children x 36,452 ops/sec ±1.45% (87 runs sampled)
pino Create Two Children x 35,483 ops/sec ±1.27% (86 runs sampled)
perj Create Three Children x 18,380 ops/sec ±4.13% (77 runs sampled)
pino Create Three Children x 18,126 ops/sec ±1.61% (83 runs sampled)
╔═══════════════════════════════╤═══════════╤═══════════╤═════════════════════╗
║ Benchmark Ops/Sec             │ perj      │ pino      │ Result              ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Common Log Operations         │ 43592.14  │ 55642.30  │ pino: 21.66% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String Message         │ 606510.94 │ 559995.12 │ perj: 7.67% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single Long String            │ 19049.85  │ 4288.59   │ perj: 77.49% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Flat Object Data              │ 338647.01 │ 391122.32 │ pino: 13.42% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Simple Object Data            │ 144779.68 │ 207603.95 │ pino: 30.26% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Complex Object Data           │ 54038.50  │ 69432.64  │ pino: 22.17% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Deep Object Data              │ 8651.70   │ 13234.78  │ pino: 34.63% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String And Object Data │ 355918.88 │ 350352.56 │ perj: 1.56% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Logging Error Objects         │ 31511.19  │ 41397.27  │ pino: 23.88% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Single Child           │ 141852.30 │ 263959.23 │ pino: 46.26% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Two Children           │ 36452.16  │ 35482.83  │ perj: 2.66% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Three Children         │ 18379.54  │ 18125.73  │ perj: 1.38% faster  ║
╚═══════════════════════════════╧═══════════╧═══════════╧═════════════════════╝

```

## Run The Test

If you would like to try out the benchmark yourself, follow these steps:

1) Clone the `perj` repository:

`git clone https://github.com/grantcarthew/node-perj`

2) Change directory into `node-perj` and install the package dependencies:

`npm install`

3) The `pino` logger is not a dependency of the `perj` package. You will need to install `pino`:

`npm install pino --no-save`.

4) Run the benchmark:

`npm run benchmark`.
