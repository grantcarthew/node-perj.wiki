## Frequently Asked Questions

### Q) How do I pretty print the log lines to the console?

A) You will need to supply a custom `write` function. See the [simple example](https://github.com/grantcarthew/node-perj/blob/master/examples/node-simple.js) to get you started.

<hr>

### Q) How can I remove sensitive information from the JSON output?

A) Change the [[stringifyFunction]] to a custom function or something like [fast-redact](https://www.npmjs.com/package/fast-redact).

<hr>

### Q) How do I query JSON log files?

A) Use the [[jq]] command line tool.


