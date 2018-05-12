## `perj` Performance and Benchmark Tests

One of the goals of `perj` was to ensure the logger worked as fast as possible. This document gives a rundown on the benchmarking process.

* [`perj` vs `pino`](#perj-vs-pino)
* [Benchmark Operations](#benchmark-operations)
* [Benchmark Results](#benchmark-results)
* [Results Explained](#results-explained)
* [Run The Test](#run-the-test)
* [Version Benchmark History](#version-benchmark-history)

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

When running the benchmark tests over 10 million loops the following performance characteristics were noted.

Common Operations: `perj` appears to be ---%  than `pino`

Common Operations with Error: `perj` appears to be ---%  than `pino`

Common Operations with Child: `perj` appears to be ---&  than `pino`

Here are the times for the 10 million loops:

| Operation                    | pino | perj |
|------------------------------|------|------|
| Common Operations            |  |  |
| Common Operations with Error |  | |
| Common Operations with Child |  |  |



Here are the results of the benchmark running on a Lenovo P50 laptop:

```sh



```

## Results Explained

There are three test cases in the benchmark:

1. Common logging operations.
1. Common logging operations with an `Error` object.
1. Common logging operations with a child logger.

### Common Logging

For common logging operations the `perj` log API is very flexible. For example you can call `log.info()` with either a single string, multiple strings, single object, multiple objects, or any mix of string and objects as the log arguments. Internally the arguments are seperated into `Strings`, `Errors`, and `Objects` before logging. This is why `perj` shows a performance hit in the first set of benchmark tests.

### Logging Error Objects.

Error object properties are not enumerable. They need special attention. The `perj` logger use analysis code from the [serializerr](https://github.com/timoxley/serializerr) package to deconstruct Error objects. This will not only log the `message` and `stack` properties, it will log any properties that have been added to the Error object. This Error analysis slows down the logging process for Error objects.

### Child Logger

The constructor options object for `perj` gets split into two parts, the operation options, and the top level properties. This splitting process slows down the logger when creating child logger objects.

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

### v0.0.2

```js


```