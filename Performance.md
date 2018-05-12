## `perj` Performance and Benchmark Tests

One of the goals of `perj` was to ensure the logger worked as fast as possible. This document gives a rundown on the benchmarking process.

* [`perj` vs `pino`](#perj-vs-pino)
* [Benchmark Operations](#benchmark-operations)
* [Benchmark Results](#benchmark-results)
* [Run The Test](#run-the-test)
* [Version Benchmark History](#version-benchmark-history)

_Note:_ The `pino` logger is feature rich and mature. Please consider using [pino](https://www.npmjs.com/package/pino) prior to choosing to use `perj`.

## `perj` vs `pino`

The decision to use a flexible logging API and intelligent error serialization has caused a minor performance hit when compared to [pino](https://github.com/pinojs/pino).

In `perj` you can log any number of strings or objects in any order. This was a design decision from the start to enable rich content in log entries.

When logging `Error` objects with `perj`, the error object is serialized down through the prototype chain looking for any extra data added to the object.

It is worth noting that `pino` has some advanced options being [extreme mode](https://getpino.io/#/docs/extreme) and [unsafe](https://getpino.io/#/docs/API?id=parameters). If you enable these options, `pino` will far out perform `perj`. Checkout the [`pino` benchmarks](https://getpino.io/#/?id=benchmarks) for more detail.

## Benchmark Operations

To determine the performance of `perj`, a [benchmark file](/grantcarthew/node-perj/blob/master/benchmarks/benchmark.js) performs different logging operations on each benchmark run. The benchmark jobs are also performed against `pino` as a comparison.

Both logging packages are configured to have a similar payload when logging a simple message.

```js

log.info('hello world')

/*

perj will log the following for the benchmark tests:
{"level":"info","lvl":30,"v":1,"hostname":"Dev","pid":239309,"time":1526111032987,"msg":"hello world","data":""}

pino will log the following for the benchmark tests:
{"level":30,"time":1526111032989,"msg":"hello world","pid":239309,"hostname":"Dev","v":1}

*/

```

### Common Operations

To benchmark common log operations the log methods are called five times per test with the following arguments:

* String message only.
* Large object.
* Small object and a string message.
* Medium object and a string message.
* Large object and a string message.

### Common Operations with Error

To see the log performance when serializing an Error object a pre-created Error object is logged prior to also running the common log operations described above.

### Common Operations with Child

To benchmark the creation and use of a child logger the common log operations above are carried out with a new child log object created within the test.

## Benchmark Results

_Note:_ I am not an expert at benchmarks. If there is something I have done wrong, please let me know.

When running the benchmark tests over 10 million loops the following performance characteristics were noted:

__Common Operations:__ `perj` appears to be 8% to 9% __faster__ than `pino`

__Common Operations with Error:__ `perj` appears to be 12% to 15% __slower__ than `pino`

__Common Operations with Child:__ `perj` appears to be 5% to 6% __faster__ than `pino`

The tests were performed on a Lenovo P50 laptop within a Debian 9 virtual machine.

See below for some [history of the benchmark tests](#version-benchmark-history).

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

## Version Benchmark History

_Note: Each time the benchmark file is run it will run the tests twice._

### v0.0.2

```sh

[2018-05-12] Lenovo P50
perjCommonOperations*10000000: 211953.173ms
pinoCommonOperations*10000000: 232990.590ms
perjCommonWithError*10000000: 363468.663ms
pinoCommonWithError*10000000: 319822.224ms
perjCommonWithChild*10000000: 249099.569ms
pinoCommonWithChild*10000000: 265694.501ms
perjCommonOperations*10000000: 207562.113ms
pinoCommonOperations*10000000: 224173.990ms
perjCommonWithError*10000000: 364081.946ms
pinoCommonWithError*10000000: 310269.152ms
perjCommonWithChild*10000000: 244835.954ms
pinoCommonWithChild*10000000: 257366.842ms

perjCommonOperations*10000000: 221902.675ms
pinoCommonOperations*10000000: 229869.434ms
perjCommonWithError*10000000: 360947.515ms
pinoCommonWithError*10000000: 321850.846ms
perjCommonWithChild*10000000: 246478.258ms
pinoCommonWithChild*10000000: 263361.427ms
perjCommonOperations*10000000: 208710.943ms
pinoCommonOperations*10000000: 228544.844ms
perjCommonWithError*10000000: 357485.934ms
pinoCommonWithError*10000000: 319188.200ms
perjCommonWithChild*10000000: 245529.891ms
pinoCommonWithChild*10000000: 266443.112ms

perjCommonOperations*10000000: 185190.976ms
pinoCommonOperations*10000000: 218888.516ms
perjCommonWithError*10000000: 348671.249ms
pinoCommonWithError*10000000: 309523.675ms
perjCommonWithChild*10000000: 238080.387ms
pinoCommonWithChild*10000000: 259901.919ms
perjCommonOperations*10000000: 211442.088ms
pinoCommonOperations*10000000: 230330.505ms
perjCommonWithError*10000000: 370577.455ms
pinoCommonWithError*10000000: 322785.969ms
perjCommonWithChild*10000000: 249316.572ms
pinoCommonWithChild*10000000: 260383.574ms

```