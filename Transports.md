## Logging Transports

The `perj` logger does not have transports like other major logging packages. This is by design so that log storage can occur outside of the application process. The correct way to use `perj` and store the JSON log entries is to pipe the standard output of your Node.js application process through to the standard input of a transport package.

```js

node app.js | node transport.js

```

For now you can use the [pino transport](https://getpino.io/#/docs/transports) packages for inspiration.

Some transport packages will be written soon and stored in the [examples](https://github.com/grantcarthew/node-perj/tree/master/examples) directory... watch this space.