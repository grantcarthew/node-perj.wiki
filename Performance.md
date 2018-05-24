## `perj` Performance and Benchmark Tests

One of the goals of `perj` was to ensure the logger worked as fast as possible. This document gives a rundown on the benchmarking process.

* [`perj` vs `pino`](#perj-vs-pino)
* [Benchmark Operations](#benchmark-operations)
* [Benchmark Results](#benchmark-results)
* [Run The Test](#run-the-test)

_Note:_ The `pino` logger is feature rich and mature. Please consider using [pino](https://www.npmjs.com/package/pino) prior to choosing to use `perj`.

## `perj` vs `pino`

_To start with it is worth noting that `perj` is designed to be used as a building block. In comparison [pino](https://github.com/pinojs/pino) is a fully mature feature rich logger. You should really check it out._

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

### Environment

* Lenovo P50 running a Debian 9 virtual machine
* Node.js v10.1.0
* `perj` v0.0.7
* `pino` v4.16.1

### Results

```sh

================================================================================
 perj vs pino Benchmark
================================================================================
perj Common Log Operations x 63,098 ops/sec ±2.31% (83 runs sampled)
pino Common Log Operations x 44,361 ops/sec ±1.68% (86 runs sampled)
perj Single String Message x 572,558 ops/sec ±2.77% (82 runs sampled)
pino Single String Message x 539,841 ops/sec ±2.54% (81 runs sampled)
perj Single Long String x 12,960 ops/sec ±1.87% (85 runs sampled)
pino Single Long String x 4,604 ops/sec ±1.54% (89 runs sampled)
perj Flat Object Data x 408,512 ops/sec ±2.48% (80 runs sampled)
pino Flat Object Data x 510,244 ops/sec ±2.38% (85 runs sampled)
perj Simple Object Data x 219,032 ops/sec ±2.20% (82 runs sampled)
pino Simple Object Data x 155,599 ops/sec ±1.92% (86 runs sampled)
perj Complex Object Data x 78,372 ops/sec ±1.85% (87 runs sampled)
pino Complex Object Data x 49,414 ops/sec ±1.72% (85 runs sampled)
perj Deep Object Data x 12,620 ops/sec ±1.95% (87 runs sampled)
pino Deep Object Data x 8,534 ops/sec ±1.80% (86 runs sampled)
perj Single String And Object Data x 397,238 ops/sec ±2.17% (80 runs sampled)
pino Single String And Object Data x 370,659 ops/sec ±2.32% (84 runs sampled)
perj Logging Error Objects x 28,496 ops/sec ±2.52% (85 runs sampled)
pino Logging Error Objects x 43,112 ops/sec ±2.37% (80 runs sampled)
perj Create Single Child x 246,773 ops/sec ±2.27% (82 runs sampled)
pino Create Single Child x 271,191 ops/sec ±2.65% (82 runs sampled)
perj Create Two Children x 35,314 ops/sec ±2.42% (82 runs sampled)
pino Create Two Children x 26,389 ops/sec ±2.26% (84 runs sampled)
perj Create Three Children x 20,010 ops/sec ±3.03% (82 runs sampled)
pino Create Three Children x 13,633 ops/sec ±1.92% (85 runs sampled)
NOTE: pino is not using extreme mode.
╔═══════════════════════════════╤═══════════╤═══════════╤═════════════════════╗
║ Benchmark Ops/Sec             │ perj      │ pino      │ Result              ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Common Log Operations         │ 63097.69  │ 44360.64  │ perj: 29.70% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String Message         │ 572558.10 │ 539840.79 │ perj: 5.71% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single Long String            │ 12960.22  │ 4604.38   │ perj: 64.47% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Flat Object Data              │ 408512.00 │ 510244.03 │ pino: 19.94% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Simple Object Data            │ 219032.17 │ 155598.85 │ perj: 28.96% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Complex Object Data           │ 78372.49  │ 49414.26  │ perj: 36.95% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Deep Object Data              │ 12620.31  │ 8534.17   │ perj: 32.38% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String And Object Data │ 397238.40 │ 370659.28 │ perj: 6.69% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Logging Error Objects         │ 28496.17  │ 43112.06  │ pino: 33.90% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Single Child           │ 246772.54 │ 271190.53 │ pino: 9.00% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Two Children           │ 35313.66  │ 26389.05  │ perj: 25.27% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Three Children         │ 20010.34  │ 13632.67  │ perj: 31.87% faster ║
╚═══════════════════════════════╧═══════════╧═══════════╧═════════════════════╝

================================================================================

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
