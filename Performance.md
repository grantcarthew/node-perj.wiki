## jrep vs pino

The decision to use a flexible constructor and logging API has caused a minor performance hit when compared to [pino](https://github.com/pinojs/pino). In `jrep` you can log any number of strings or objects in any order. This was a design decision from the start to enable rich content in log entries.

After performing 1,000,000 log operations the `pino` logger ended up being around 10% to 20% faster. If using the risky _unsafe_ and _extreme_ options with `pino`, it will be significantly faster than `jrep`.

If you want the fastest logger and you are happy with the API and resulting JSON output from `pino`, then head over to the [pino repository](https://github.com/pinojs/pino) and have a closer look.

## Benchmark Tests

If you would like to try out the benchmark yourself, follow these steps:

1) Clone the `jrep` repository:

`git clone https://github.com/grantcarthew/node-jrep`

2) Change directory into `node-jrep` and install the package dependencies:

`npm install`

3) The `pino` logger is not a dependency of the `jrep` package. You will need to install `pino`:

`npm install pino`.

4) Run the benchmark:

`npm run benchmark`.

Here are the results of the benchmark running on a Lenovo P50 laptop:

```sh

jrepCommonOperations*1000000: 23901.047ms
pinoCommonOperations*1000000: 19054.185ms
jrepCommonWithError*1000000: 73884.355ms
pinoCommonWithError*1000000: 63429.441ms
jrepCommonWithChild*1000000: 48046.529ms
pinoCommonWithChild*1000000: 24731.097ms
jrepCommonOperations*1000000: 23381.422ms
pinoCommonOperations*1000000: 19523.328ms
jrepCommonWithError*1000000: 73476.008ms
pinoCommonWithError*1000000: 59666.585ms
jrepCommonWithChild*1000000: 47713.016ms
pinoCommonWithChild*1000000: 23578.636ms

```