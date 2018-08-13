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

Prior to `pino` v5, `perj` was faster in most of the benchmarks. With the release of `pino` v5 and the addition of the [[JSON Serialization|notation copy module]] in `perj`, the performance has dropped. As stated above, performance is not the primary goal of `perj` so this is to be expected.

### Environment

* Lenovo P50 running a Debian 9 virtual machine
* Node.js v10.8.0
* `perj` v2.0.1
* `pino` v5.0.3

### Results

```sh

================================================================================
 perj vs pino Benchmark
================================================================================
NOTE: pino is not using extreme mode.
perj Common Log Operations x 51,152 ops/sec ±1.26% (86 runs sampled)
pino Common Log Operations x 63,684 ops/sec ±1.34% (86 runs sampled)
perj Single String Message x 664,451 ops/sec ±2.35% (87 runs sampled)
pino Single String Message x 638,973 ops/sec ±1.97% (86 runs sampled)
perj Single Long String x 19,047 ops/sec ±2.41% (81 runs sampled)
pino Single Long String x 4,633 ops/sec ±0.53% (92 runs sampled)
perj Flat Object Data x 371,542 ops/sec ±2.88% (87 runs sampled)
pino Flat Object Data x 480,644 ops/sec ±2.04% (89 runs sampled)
perj Simple Object Data x 186,818 ops/sec ±1.96% (89 runs sampled)
pino Simple Object Data x 232,764 ops/sec ±1.52% (92 runs sampled)
perj Complex Object Data x 59,456 ops/sec ±1.07% (86 runs sampled)
pino Complex Object Data x 75,966 ops/sec ±0.97% (89 runs sampled)
perj Deep Object Data x 9,732 ops/sec ±0.99% (87 runs sampled)
pino Deep Object Data x 14,653 ops/sec ±0.84% (90 runs sampled)
perj Single String And Object Data x 390,889 ops/sec ±3.34% (85 runs sampled)
pino Single String And Object Data x 378,497 ops/sec ±1.68% (87 runs sampled)
perj Logging Error Objects x 35,676 ops/sec ±2.04% (86 runs sampled)
pino Logging Error Objects x 45,918 ops/sec ±1.93% (89 runs sampled)
perj Create Single Child x 152,275 ops/sec ±1.70% (86 runs sampled)
pino Create Single Child x 297,302 ops/sec ±1.53% (86 runs sampled)
perj Create Two Children x 39,006 ops/sec ±1.28% (90 runs sampled)
pino Create Two Children x 38,850 ops/sec ±1.43% (84 runs sampled)
perj Create Three Children x 22,271 ops/sec ±0.98% (89 runs sampled)
pino Create Three Children x 19,839 ops/sec ±0.82% (87 runs sampled)
╔═══════════════════════════════╤═══════════╤═══════════╤═════════════════════╗
║ Benchmark Ops/Sec             │ perj      │ pino      │ Result              ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Common Log Operations         │ 51152.05  │ 63683.50  │ pino: 19.68% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String Message         │ 664451.41 │ 638973.32 │ perj: 3.83% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single Long String            │ 19047.26  │ 4632.51   │ perj: 75.68% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Flat Object Data              │ 371541.58 │ 480644.14 │ pino: 22.70% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Simple Object Data            │ 186818.14 │ 232763.85 │ pino: 19.74% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Complex Object Data           │ 59455.62  │ 75966.12  │ pino: 21.73% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Deep Object Data              │ 9731.76   │ 14653.03  │ pino: 33.59% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String And Object Data │ 390889.29 │ 378497.36 │ perj: 3.17% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Logging Error Objects         │ 35676.03  │ 45918.07  │ pino: 22.31% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Single Child           │ 152274.67 │ 297302.17 │ pino: 48.78% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Two Children           │ 39006.40  │ 38850.31  │ perj: 0.40% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Three Children         │ 22270.94  │ 19838.51  │ perj: 10.92% faster ║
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
