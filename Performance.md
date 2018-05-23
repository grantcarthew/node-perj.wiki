## `perj` Performance and Benchmark Tests

One of the goals of `perj` was to ensure the logger worked as fast as possible. This document gives a rundown on the benchmarking process.

* [`perj` vs `pino`](#perj-vs-pino)
* [Benchmark Operations](#benchmark-operations)
* [Benchmark Results](#benchmark-results)
* [Run The Test](#run-the-test)
* [Version Benchmark History](#version-benchmark-history)

_Note:_ The `pino` logger is feature rich and mature. Please consider using [pino](https://www.npmjs.com/package/pino) prior to choosing to use `perj`.

## `perj` vs `pino`

_To start with it is worth noting that `perj` is designed to be used as a building block. In comparison [pino](https://github.com/pinojs/pino) if a fully mature feature rich logger. You should really check it out._

The job of optimizing `perj` has been simple because [pino](https://github.com/pinojs/pino) is an extremely fast logger. To test the performance of `perj` all that needed doing was to compare its speed to `pino`.

If you review the primary goals of the `perj` logger you will see that `Fast` is not on the top of the list. It is still a goal of this package however not at the expense of the API. In `perj` you can log any number of strings or objects in any order. This was a design decision from the start to enable rich content in log entries.

When logging `Error` objects with `perj`, the error object is serialized up through the prototype chain looking for any extra data added to the object. This was also a design decision with the knowledge that logging `Error` objects would be slow compared to `pino`. Keeping in mind that exceptions should be at a minimum, priority on error content trumped performance.

It is worth noting that `pino` has some advanced options being [extreme mode](https://getpino.io/#/docs/extreme) and [unsafe](https://getpino.io/#/docs/API?id=parameters). If you enable these options, `pino` will far out perform `perj`. Checkout the [`pino` benchmarks](https://getpino.io/#/?id=benchmarks) for more detail.

## Benchmark Operations

To determine the performance of `perj`, a [benchmark file](/grantcarthew/node-perj/blob/master/benchmarks/benchmark-compare.js) performs different logging operations. The benchmark jobs are also performed against `pino` as a comparison.

For the benchmark tests, both logging packages are configured to have a similar payload when logging a simple message.

```js

log.info('hello world')

/*

perj will log the following for the benchmark tests:
{"level":"info","lvl":30,"v":1,"hostname":"Dev","pid":239309,"time":1526111032987,"msg":"hello world","data":""}

pino will log the following for the benchmark tests:
{"level":30,"time":1526111032989,"msg":"hello world","pid":239309,"hostname":"Dev","v":1}

*/

```

## Benchmark Results

```sh
perj Common Log Operations x 63,877 ops/sec ±2.22% (84 runs sampled)
pino Common Log Operations x 41,148 ops/sec ±3.90% (80 runs sampled)
perj Single String Message x 656,706 ops/sec ±2.15% (81 runs sampled)
pino Single String Message x 565,075 ops/sec ±2.83% (83 runs sampled)
perj Single Long String x 11,513 ops/sec ±3.01% (80 runs sampled)
pino Single Long String x 4,192 ops/sec ±1.43% (87 runs sampled)
perj Flat Object Data x 410,356 ops/sec ±2.65% (75 runs sampled)
pino Flat Object Data x 501,651 ops/sec ±2.22% (86 runs sampled)
perj Simple Object Data x 212,588 ops/sec ±1.72% (84 runs sampled)
pino Simple Object Data x 159,325 ops/sec ±1.86% (85 runs sampled)
perj Complex Object Data x 79,071 ops/sec ±1.54% (86 runs sampled)
pino Complex Object Data x 46,407 ops/sec ±3.21% (81 runs sampled)
perj Deep Object Data x 11,789 ops/sec ±2.60% (82 runs sampled)
pino Deep Object Data x 8,674 ops/sec ±1.46% (85 runs sampled)
perj Single String And Object Data x 433,250 ops/sec ±2.68% (83 runs sampled)
pino Single String And Object Data x 389,189 ops/sec ±2.72% (84 runs sampled)
perj Logging Error Objects x 30,298 ops/sec ±1.74% (88 runs sampled)
pino Logging Error Objects x 46,377 ops/sec ±2.03% (83 runs sampled)
perj Create Single Child x 112,487 ops/sec ±3.49% (78 runs sampled)
pino Create Single Child x 261,352 ops/sec ±2.57% (82 runs sampled)
perj Create Two Children x 25,260 ops/sec ±3.30% (79 runs sampled)
pino Create Two Children x 22,490 ops/sec ±3.00% (78 runs sampled)
perj Create Three Children x 14,789 ops/sec ±4.01% (77 runs sampled)
pino Create Three Children x 12,379 ops/sec ±2.34% (78 runs sampled)
NOTE: pino is not using extreme mode.
╔═══════════════════════════════╤═══════════╤═══════════╤═════════════════════╗
║ Benchmark Ops/Sec             │ perj      │ pino      │ Result              ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Common Log Operations         │ 63876.96  │ 41148.38  │ perj: 35.58% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String Message         │ 656706.30 │ 565074.90 │ perj: 13.95% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single Long String            │ 11513.24  │ 4191.93   │ perj: 63.59% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Flat Object Data              │ 410356.48 │ 501651.50 │ pino: 18.20% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Simple Object Data            │ 212587.64 │ 159324.84 │ perj: 25.05% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Complex Object Data           │ 79070.85  │ 46407.13  │ perj: 41.31% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Deep Object Data              │ 11788.68  │ 8674.24   │ perj: 26.42% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String And Object Data │ 433249.60 │ 389189.04 │ perj: 10.17% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Logging Error Objects         │ 30298.35  │ 46377.05  │ pino: 34.67% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Single Child           │ 112486.52 │ 261351.95 │ pino: 56.96% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Two Children           │ 25260.13  │ 22490.24  │ perj: 10.97% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Three Children         │ 14789.17  │ 12378.86  │ perj: 16.30% faster ║
╚═══════════════════════════════╧═══════════╧═══════════╧═════════════════════╝

```

The tests were performed on a Lenovo P50 laptop within a Debian 9 virtual machine.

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
