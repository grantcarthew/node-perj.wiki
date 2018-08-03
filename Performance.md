## `perj` Performance and Benchmark Tests

One of the goals of `perj` was to ensure the logger worked as fast as possible. This document gives a rundown on the benchmarking process.

* [`perj` vs `pino`](#perj-vs-pino)
* [Benchmark Operations](#benchmark-operations)
* [Benchmark Results](#benchmark-results)
* [Run The Test](#run-the-test)

## `perj` vs `pino`

_To start with it is worth noting that `perj` is designed to be used as a building block. In comparison [pino](https://github.com/pinojs/pino) is a fully mature feature rich logger. You should really check it out._

Testing the performance of `perj` has been a simple process thanks to the logging benchmark being set by [pino](https://github.com/pinojs/pino). By running benchmarks that compare `perj` to `pino` we can see if `perj` can stand up to the tried and true standard.

If you review the primary goals of the `perj` logger you will see that `Fast` is not on the top of the list. It is still a goal of this package however not at the expense of the API. In `perj` you can log any number of strings or objects in any order. This was a design decision from the start to enable rich content in log entries.

When logging `Error` objects with `perj`, the error object is [[serialized|serializeErrorFunction]] recursively looking for any extra data added to the object. This was also a design decision with the knowledge that logging `Error` objects would be slow compared to `pino`. Keeping in mind that exceptions should be at a minimum, priority on error content trumped performance. You can change this serialization function using the [[serializeErrorFunction]] option.

It is worth noting that `pino` has some advanced options being [extreme mode](https://getpino.io/#/docs/extreme) and [unsafe](https://getpino.io/#/docs/API?id=parameters). If you enable these options, `pino` will out perform `perj`. Checkout the [`pino` benchmarks](https://getpino.io/#/?id=benchmarks) for more detail.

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

### Environment

* Lenovo P50 running a Debian 9 virtual machine
* Node.js v10.8.0
* `perj` v2.0.1
* `pino` v4.17.6

### Results

```sh

================================================================================
 perj vs pino Benchmark
================================================================================
NOTE: pino is not using extreme mode.
perj Common Log Operations x 49,854 ops/sec ±1.04% (83 runs sampled)
pino Common Log Operations x 42,209 ops/sec ±0.90% (88 runs sampled)
perj Single String Message x 645,823 ops/sec ±2.44% (80 runs sampled)
pino Single String Message x 545,988 ops/sec ±2.21% (84 runs sampled)
perj Single Long String x 19,000 ops/sec ±2.59% (83 runs sampled)
pino Single Long String x 4,339 ops/sec ±0.91% (88 runs sampled)
perj Flat Object Data x 371,145 ops/sec ±1.90% (84 runs sampled)
pino Flat Object Data x 379,174 ops/sec ±1.59% (85 runs sampled)
perj Simple Object Data x 185,286 ops/sec ±1.57% (86 runs sampled)
pino Simple Object Data x 153,325 ops/sec ±1.04% (88 runs sampled)
perj Complex Object Data x 57,434 ops/sec ±0.78% (89 runs sampled)
pino Complex Object Data x 47,862 ops/sec ±0.82% (88 runs sampled)
perj Deep Object Data x 9,264 ops/sec ±0.96% (88 runs sampled)
pino Deep Object Data x 8,211 ops/sec ±0.83% (89 runs sampled)
perj Single String And Object Data x 378,148 ops/sec ±2.19% (83 runs sampled)
pino Single String And Object Data x 348,708 ops/sec ±2.53% (81 runs sampled)
perj Logging Error Objects x 33,759 ops/sec ±1.34% (85 runs sampled)
pino Logging Error Objects x 41,914 ops/sec ±1.55% (86 runs sampled)
perj Create Single Child x 180,620 ops/sec ±2.05% (81 runs sampled)
pino Create Single Child x 267,441 ops/sec ±1.39% (86 runs sampled)
perj Create Two Children x 34,285 ops/sec ±3.56% (78 runs sampled)
pino Create Two Children x 28,104 ops/sec ±3.04% (77 runs sampled)
perj Create Three Children x 20,478 ops/sec ±2.39% (80 runs sampled)
pino Create Three Children x 14,703 ops/sec ±2.38% (79 runs sampled)
╔═══════════════════════════════╤═══════════╤═══════════╤═════════════════════╗
║ Benchmark Ops/Sec             │ perj      │ pino      │ Result              ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Common Log Operations         │ 49854.15  │ 42209.00  │ perj: 15.34% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String Message         │ 645823.24 │ 545988.03 │ perj: 15.46% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single Long String            │ 19000.13  │ 4339.31   │ perj: 77.16% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Flat Object Data              │ 371145.45 │ 379174.44 │ pino: 2.12% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Simple Object Data            │ 185285.59 │ 153324.83 │ perj: 17.25% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Complex Object Data           │ 57434.10  │ 47861.63  │ perj: 16.67% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Deep Object Data              │ 9264.21   │ 8210.91   │ perj: 11.37% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String And Object Data │ 378147.61 │ 348708.29 │ perj: 7.79% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Logging Error Objects         │ 33758.54  │ 41913.54  │ pino: 19.46% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Single Child           │ 180619.99 │ 267441.18 │ pino: 32.46% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Two Children           │ 34285.34  │ 28103.79  │ perj: 18.03% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Three Children         │ 20477.93  │ 14703.16  │ perj: 28.20% faster ║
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
