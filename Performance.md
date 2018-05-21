## `perj` Performance and Benchmark Tests

One of the goals of `perj` was to ensure the logger worked as fast as possible. This document gives a rundown on the benchmarking process.

* [`perj` vs `pino`](#perj-vs-pino)
* [Benchmark Operations](#benchmark-operations)
* [Benchmark Results](#benchmark-results)
* [Run The Test](#run-the-test)
* [Version Benchmark History](#version-benchmark-history)

_Note:_ The `pino` logger is feature rich and mature. Please consider using [pino](https://www.npmjs.com/package/pino) prior to choosing to use `perj`.

## `perj` vs `pino`

_To start with it is worth noting that `perj` is a very basic logging package designed to be used as a building block. In comparison [pino](https://github.com/pinojs/pino) if a fully mature feature rich logger. You should really check it out._

The decision to use a flexible logging API and intelligent error serialization has caused a minor performance hit when compared to [pino](https://github.com/pinojs/pino).

In `perj` you can log any number of strings or objects in any order. This was a design decision from the start to enable rich content in log entries.

When logging `Error` objects with `perj`, the error object is serialized up through the prototype chain looking for any extra data added to the object.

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

### Error Logging

To see the log performance when serializing an Error object, five pre-created Error objects are logged.

### Create Child

To benchmark the creation and use of a child logger, two new child log objects are created within the test and an message is logged with each.

## Benchmark Results

```sh
perj Common Log Operations x 60,647 ops/sec ±2.43% (84 runs sampled)
pino Common Log Operations x 43,243 ops/sec ±1.59% (84 runs sampled)
perj Single String Message x 465,897 ops/sec ±2.61% (82 runs sampled)
pino Single String Message x 510,141 ops/sec ±3.02% (77 runs sampled)
perj Single Long String x 9,830 ops/sec ±2.54% (80 runs sampled)
pino Single Long String x 4,162 ops/sec ±1.57% (85 runs sampled)
perj Single Object Data x 390,121 ops/sec ±2.46% (78 runs sampled)
pino Single Object Data x 508,347 ops/sec ±2.73% (83 runs sampled)
perj Deep Object Data x 12,943 ops/sec ±1.48% (88 runs sampled)
pino Deep Object Data x 8,695 ops/sec ±1.63% (86 runs sampled)
perj Single String And Object Data x 398,137 ops/sec ±2.56% (86 runs sampled)
pino Single String And Object Data x 382,279 ops/sec ±2.34% (86 runs sampled)
perj Logging Error Objects x 29,098 ops/sec ±2.36% (85 runs sampled)
pino Logging Error Objects x 44,621 ops/sec ±1.80% (85 runs sampled)
perj Create Single Child x 115,590 ops/sec ±1.98% (81 runs sampled)
pino Create Single Child x 275,415 ops/sec ±2.06% (84 runs sampled)
perj Create Three Children x 15,848 ops/sec ±2.42% (81 runs sampled)
pino Create Three Children x 13,940 ops/sec ±1.56% (88 runs sampled)
perj Create Five Children x 8,546 ops/sec ±2.62% (80 runs sampled)
pino Create Five Children x 6,677 ops/sec ±1.92% (82 runs sampled)
NOTE: pino is not using extreme mode.
╔═══════════════════════════════╤═══════════╤═══════════╤═════════════════════╗
║ Benchmark Ops/Sec             │ perj      │ pino      │ Result              ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Common Log Operations         │ 60646.77  │ 43243.23  │ perj: 28.70% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String Message         │ 465896.50 │ 510141.23 │ pino: 8.67% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single Long String            │ 9830.49   │ 4161.92   │ perj: 57.66% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single Object Data            │ 390121.25 │ 508347.19 │ pino: 23.26% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Deep Object Data              │ 12943.34  │ 8694.63   │ perj: 32.83% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Single String And Object Data │ 398136.79 │ 382279.40 │ perj: 3.98% faster  ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Logging Error Objects         │ 29097.94  │ 44621.32  │ pino: 34.79% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Single Child           │ 115590.06 │ 275414.75 │ pino: 58.03% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Three Children         │ 15848.25  │ 13940.03  │ perj: 12.04% faster ║
╟───────────────────────────────┼───────────┼───────────┼─────────────────────╢
║ Create Five Children          │ 8546.14   │ 6677.13   │ perj: 21.87% faster ║
╚═══════════════════════════════╧═══════════╧═══════════╧═════════════════════╝
```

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

### v0.0.5 - [2018-05-17] - New `passThrough` option.

```sh

perjCommonOperations*1000000: 40481.224ms
pinoCommonOperations*1000000: 51547.673ms
perjLogErrors*1000000: 52851.178ms
pinoLogErrors*1000000: 38381.419ms
perjCreateChild*1000000: 55382.964ms
pinoCreateChild*1000000: 58546.219ms
perjCommonOperations*1000000: 37768.729ms
pinoCommonOperations*1000000: 53209.095ms
perjLogErrors*1000000: 57061.031ms
pinoLogErrors*1000000: 39782.637ms
perjCreateChild*1000000: 54958.164ms
pinoCreateChild*1000000: 63000.307ms

perjCommonOperations*1000000: 41864.063ms
pinoCommonOperations*1000000: 54971.259ms
perjLogErrors*1000000: 55436.472ms
pinoLogErrors*1000000: 39007.535ms
perjCreateChild*1000000: 55097.577ms
pinoCreateChild*1000000: 63665.125ms
perjCommonOperations*1000000: 42504.206ms
pinoCommonOperations*1000000: 54896.494ms
perjLogErrors*1000000: 57386.454ms
pinoLogErrors*1000000: 39696.452ms
perjCreateChild*1000000: 54535.835ms
pinoCreateChild*1000000: 59877.513ms

perjCommonOperations*1000000: 41052.586ms
pinoCommonOperations*1000000: 52494.557ms
perjLogErrors*1000000: 52593.082ms
pinoLogErrors*1000000: 39224.375ms
perjCreateChild*1000000: 54706.311ms
pinoCreateChild*1000000: 60812.625ms
perjCommonOperations*1000000: 41694.980ms
pinoCommonOperations*1000000: 53886.822ms
perjLogErrors*1000000: 55324.709ms
pinoLogErrors*1000000: 40511.344ms
perjCreateChild*1000000: 55004.031ms
pinoCreateChild*1000000: 63509.218ms

```

### v0.0.3 - [2018-05-14] Lenovo P50

```sh

perjCommonOperations*1000000: 21290.290ms
pinoCommonOperations*1000000: 22545.939ms
perjLogErrors*1000000: 54384.423ms
pinoLogErrors*1000000: 40073.030ms
perjCreateChild*1000000: 53604.216ms
pinoCreateChild*1000000: 74133.078ms
perjCommonOperations*1000000: 23456.996ms
pinoCommonOperations*1000000: 22504.599ms
perjLogErrors*1000000: 67685.615ms
pinoLogErrors*1000000: 46234.603ms
perjCreateChild*1000000: 62609.007ms
pinoCreateChild*1000000: 69243.511ms

perjCommonOperations*10000000: 187997.236ms
pinoCommonOperations*10000000: 220090.398ms
perjLogErrors*10000000: 712864.523ms
pinoLogErrors*10000000: 425622.179ms
perjCreateChild*10000000: 603857.438ms
pinoCreateChild*10000000: 650634.799ms
perjCommonOperations*10000000: 218345.216ms
pinoCommonOperations*10000000: 226936.829ms
perjLogErrors*10000000: 619984.278ms
pinoLogErrors*10000000: 437733.621ms
perjCreateChild*10000000: 647178.691ms
pinoCreateChild*10000000: 708353.445ms

perjCommonOperations*10000000: 197742.260ms
pinoCommonOperations*10000000: 221740.101ms
perjLogErrors*10000000: 599044.505ms
pinoLogErrors*10000000: 437556.255ms
perjCreateChild*10000000: 629347.002ms
pinoCreateChild*10000000: 723454.587ms
perjCommonOperations*10000000: 206614.868ms
pinoCommonOperations*10000000: 216039.248ms
perjLogErrors*10000000: 600528.965ms
pinoLogErrors*10000000: 406881.939ms
perjCreateChild*10000000: 588275.406ms
pinoCreateChild*10000000: 688000.797ms

perjCommonOperations*10000000: 194998.022ms
pinoCommonOperations*10000000: 200475.779ms
perjLogErrors*10000000: 568836.751ms
pinoLogErrors*10000000: 391010.481ms
perjCreateChild*10000000: 509070.307ms
pinoCreateChild*10000000: 632736.682ms
perjCommonOperations*10000000: 220656.036ms
pinoCommonOperations*10000000: 235209.621ms
perjLogErrors*10000000: 542932.211ms
pinoLogErrors*10000000: 409723.879ms
perjCreateChild*10000000: 515817.710ms
pinoCreateChild*10000000: 633623.602ms

```

__Summary__

Percent `perj` vs `pino` (+ means `perj` is faster)

| Common Operations | Error Logging | Create Child |
|-------------------|---------------|--------------|
|  5.57%             | -35.71%       | 27.69%       |
| -4.23% | -46.40% | 9.58% |
| 14.58% |-67.49% | 7.19% |
3.79% | -41.64% | 8.64% |
10.82% | -36.91% | 13.01% |
4.36% | -47.59% | 14.49% |
2.73% | -45.48% | 19.54% |


### v0.0.2 - [2018-05-12] Lenovo P50

```sh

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