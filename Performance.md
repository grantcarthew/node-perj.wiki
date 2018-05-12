## `perj` vs `pino`

The decision to use a flexible logging API and intelligent error serialization has caused a minor performance hit when compared to [pino](https://github.com/pinojs/pino).

In `perj` you can log any number of strings or objects in any order. This was a design decision from the start to enable rich content in log entries.

When logging `Error` objects with `perj`, the error object is serialized down through the prototype chain looking for any extra data added to the object.

## Benchmark Operations

To determine the performance of `perj`, a benchmark file performs different logging operations on each benchmark run as described below. The benchmark jobs are also performed against `pino` as a comparison:

__Common Operations__

To benchmark common log operations the log methods are called five times per test with the following arguments:

* String message only.
* Large object.
* Small object and a string message.
* Medium object and a string message.
* Large object and a string message.

__Common Operations with Error__

To see the log performance when serializing an Error object a pre-created Error object is logged prior to also running the common log operations described above.

__Common Operations with Child__

To benchmark the creation and use of a child logger the common log operations above are carried out with a new child log object.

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

## Benchmark Tests

If you would like to try out the benchmark yourself, follow these steps:

1) Clone the `perj` repository:

`git clone https://github.com/grantcarthew/node-perj`

2) Change directory into `node-perj` and install the package dependencies:

`npm install`

3) The `pino` logger is not a dependency of the `perj` package. You will need to install `pino`:

`npm install pino --no-save`.

4) Run the benchmark:

`npm run benchmark`.

Here are the results of the benchmark running on a Lenovo P50 laptop:

```sh

perjCommonOperations*1000000: 23901.047ms
pinoCommonOperations*1000000: 19054.185ms
perjCommonWithError*1000000: 73884.355ms
pinoCommonWithError*1000000: 63429.441ms
perjCommonWithChild*1000000: 48046.529ms
pinoCommonWithChild*1000000: 24731.097ms
perjCommonOperations*1000000: 23381.422ms
pinoCommonOperations*1000000: 19523.328ms
perjCommonWithError*1000000: 73476.008ms
pinoCommonWithError*1000000: 59666.585ms
perjCommonWithChild*1000000: 47713.016ms
pinoCommonWithChild*1000000: 23578.636ms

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

