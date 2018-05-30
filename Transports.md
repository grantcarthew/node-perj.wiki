## Logging Transports

The `perj` logger does not have transports like other major logging packages. This is by design so that log storage can occur outside of the application process. The correct way to use `perj` and store the JSON log entries is to pipe the standard output of your Node.js application process through to the standard input of a transport package.

```js

node app.js | node transport.js

```

See the [examples](https://github.com/grantcarthew/node-perj/tree/master/examples) with `stdin` in the file name. These examples are custom transports you can use by piping your application `stdin` into the example file.

You could also use some of the [pino transport](https://getpino.io/#/docs/transports) packages for inspiration.
