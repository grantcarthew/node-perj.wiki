## `perj` Object

When you `require` the `perj` package in your code you will receive the `perj` Object. This Object only has to members to its API; `create` and `dateTimeFunctions`.

```js

const perj = require('perj')

const log = perj.create() // creates a logger object
const dt = perj.dateTimeFunctions.epoch // get a copy of the epoch function

```

Read more about [[perj.create]] and [[perj.dateTimeFunctions]] on their API documents. 👉
