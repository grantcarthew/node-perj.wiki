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

When logging `Error` objects with `perj`, the error object is [[serialized|serializeErrorFunction]] up through the prototype chain looking for any extra data added to the object. This was also a design decision with the knowledge that logging `Error` objects would be slow compared to `pino`. Keeping in mind that exceptions should be at a minimum, priority on error content trumped performance. You can change this serialization function using the [[serializeErrorFunction]] option.

It is worth noting that `pino` has some advanced options being [extreme mode](https://getpino.io/#/docs/extreme) and [unsafe](https://getpino.io/#/docs/API?id=parameters). If you enable these options, `pino` will far out perform `perj`. Checkout the [`pino` benchmarks](https://getpino.io/#/?id=benchmarks) for more detail.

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
* Node.js v10.1.0
* `perj` v1.0.0
* `pino` v4.17.3

### Results

```sh

================================================================================
 perj vs pino Benchmark
================================================================================
NOTE: pino is not using extreme mode.
perj Common Log Operations x 53,455 ops/sec ±3.49% (77 runs sampled)
pino Common Log Operations x 35,241 ops/sec ±2.18% (78 runs sampled)
perj Single String Message x 551,886 ops/sec ±2.94% (77 runs sampled)
pino Single String Message x 535,255 ops/sec ±2.68% (84 runs sampled)
perj Single Long String x 12,419 ops/sec ±2.60% (82 runs sampled)
pino Single Long String x 4,697 ops/sec ±1.60% (86 runs sampled)
perj Flat Object Data x 376,189 ops/sec ±2.24% (79 runs sampled)
pino Flat Object Data x 356,377 ops/sec ±2.12% (80 runs sampled)
perj Simple Object Data x 199,149 ops/sec ±4.26% (80 runs sampled)
pino Simple Object Data x 126,865 ops/sec ±3.74% (79 runs sampled)
perj Complex Object Data x 70,129 ops/sec ±1.52% (84 runs sampled)
pino Complex Object Data x 44,128 ops/sec ±2.66% (82 runs sampled)
perj Deep Object Data x 12,816 ops/sec ±1.44% (83 runs sampled)
pino Deep Object Data x 8,940 ops/sec ±1.14% (91 runs sampled)
perj Single String And Object Data x 390,613 ops/sec ±2.41% (79 runs sampled)
pino Single String And Object Data x 375,301 ops/sec ±1.82% (85 runs sampled)
perj Logging Error Objects x 22,704 ops/sec ±1.09% (89 runs sampled)
pino Logging Error Objects x 44,110 ops/sec ±1.95% (86 runs sampled)
perj Create Single Child x 200,177 ops/sec ±1.41% (89 runs sampled)
pino Create Single Child x 273,024 ops/sec ±1.72% (83 runs sampled)
perj Create Two Children x 34,366 ops/sec ±0.99% (89 runs sampled)
pino Create Two Children x 27,180 ops/sec ±1.48% (83 runs sampled)
perj Create Three Children x 16,903 ops/sec ±2.70% (78 runs sampled)
pino Create Three Children x 13,852 ops/sec ±1.51% (87 runs sampled)
╔═══════════════════════════════╤═══════════╤═══════════╤═════════════════════╗
║ Benchmark Ops/Sec             │ perj      │ pino      │ Result              ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Common Log Operations         │ 53455.31  │ 35240.80  │ perj: 34.07% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String Message         │ 551886.03 │ 535254.83 │ perj: 3.01% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single Long String            │ 12419.49  │ 4697.30   │ perj: 62.18% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Flat Object Data              │ 376188.71 │ 356377.03 │ perj: 5.27% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Simple Object Data            │ 199148.62 │ 126865.45 │ perj: 36.30% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Complex Object Data           │ 70129.46  │ 44127.77  │ perj: 37.08% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Deep Object Data              │ 12815.50  │ 8940.23   │ perj: 30.24% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String And Object Data │ 390612.86 │ 375300.92 │ perj: 3.92% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Logging Error Objects         │ 22704.07  │ 44110.46  │ pino: 48.53% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Single Child           │ 200176.63 │ 273024.16 │ pino: 26.68% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Two Children           │ 34365.95  │ 27180.48  │ perj: 20.91% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Three Children         │ 16903.26  │ 13851.57  │ perj: 18.05% faster ║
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
