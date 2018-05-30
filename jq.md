## Using `jq`

The [jq](https://stedolan.github.io/jq/) command line tool is an excellent way of analyzing your log files. If you are logging to file and need to view or query the logs for debugging, this is the tool to use.

Go to the [documentation](https://stedolan.github.io/jq/) for `jq` and learn how to use it. Test it out on [jq play}(https://jqplay.org/). Here is a taste:

```sh

# Pretty print the log to the console.
jq . app.log

# Filter out just the 'msg' key.
jq .msg app.log

# Filter out just the error logs.
jq 'if .level == "error" then . else empty end' app.log

# Filter out the error logs and just display the error messages.
jq 'if .level == "error" then .data.message else empty end' app.log

```
