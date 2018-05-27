## `perj` Object

When you `require` the `perj` package in your code you will receive the `perj` Object. This Object only has to members to its API; `create` and `dateTimeFunctions`.

```js

const { Perj, dateTimeFunctions } = require('perj')

const log = new Perj() // creates a logger object
const dt = dateTimeFunctions.epoch // get a copy of the epoch function

```

Read more about [[new Perj]] and [[dateTimeFunctions]] on their API documents. 👉
