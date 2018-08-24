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
* `perj` v3.0.0
* `pino` v5.3.0

### Results

```sh

================================================================================
 perj vs pino Benchmark
================================================================================
NOTE: pino is not using extreme mode.
perj Common Log Operations x 42,644 ops/sec ±1.70% (79 runs sampled)
pino Common Log Operations x 52,878 ops/sec ±2.28% (80 runs sampled)
perj Single String Message x 615,648 ops/sec ±1.92% (80 runs sampled)
pino Single String Message x 557,808 ops/sec ±2.29% (84 runs sampled)
perj Single Long String x 19,114 ops/sec ±2.29% (83 runs sampled)
pino Single Long String x 4,322 ops/sec ±0.70% (88 runs sampled)
perj Flat Object Data x 342,929 ops/sec ±3.21% (82 runs sampled)
pino Flat Object Data x 424,886 ops/sec ±1.80% (85 runs sampled)
perj Simple Object Data x 175,375 ops/sec ±2.09% (82 runs sampled)
pino Simple Object Data x 199,108 ops/sec ±1.77% (84 runs sampled)
perj Complex Object Data x 51,628 ops/sec ±2.31% (81 runs sampled)
pino Complex Object Data x 68,898 ops/sec ±1.07% (86 runs sampled)
perj Deep Object Data x 8,521 ops/sec ±2.13% (85 runs sampled)
pino Deep Object Data x 13,375 ops/sec ±0.90% (87 runs sampled)
perj Single String And Object Data x 362,179 ops/sec ±3.47% (80 runs sampled)
pino Single String And Object Data x 349,231 ops/sec ±1.76% (80 runs sampled)
perj Logging Error Objects x 31,020 ops/sec ±2.13% (82 runs sampled)
pino Logging Error Objects x 39,910 ops/sec ±2.56% (83 runs sampled)
perj Create Single Child x 142,410 ops/sec ±1.65% (86 runs sampled)
pino Create Single Child x 270,368 ops/sec ±1.75% (81 runs sampled)
perj Create Two Children x 37,882 ops/sec ±1.42% (88 runs sampled)
pino Create Two Children x 35,289 ops/sec ±2.26% (82 runs sampled)
perj Create Three Children x 19,173 ops/sec ±2.59% (81 runs sampled)
pino Create Three Children x 18,935 ops/sec ±0.90% (86 runs sampled)
╔═══════════════════════════════╤═══════════╤═══════════╤═════════════════════╗
║ Benchmark Ops/Sec             │ perj      │ pino      │ Result              ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Common Log Operations         │ 42644.17  │ 52878.14  │ pino: 19.35% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String Message         │ 615648.32 │ 557808.10 │ perj: 9.40% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single Long String            │ 19114.36  │ 4321.67   │ perj: 77.39% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Flat Object Data              │ 342928.73 │ 424886.37 │ pino: 19.29% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Simple Object Data            │ 175374.60 │ 199108.35 │ pino: 11.92% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Complex Object Data           │ 51627.69  │ 68898.17  │ pino: 25.07% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Deep Object Data              │ 8521.37   │ 13374.93  │ pino: 36.29% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String And Object Data │ 362178.72 │ 349230.69 │ perj: 3.58% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Logging Error Objects         │ 31020.37  │ 39910.27  │ pino: 22.27% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Single Child           │ 142409.80 │ 270367.93 │ pino: 47.33% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Two Children           │ 37881.59  │ 35288.56  │ perj: 6.85% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Three Children         │ 19173.46  │ 18935.23  │ perj: 1.24% faster  ║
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
