## Method Signature

### `log.parent`

__Type:__ `Property` Read Only

__Get:__ Returns the parent logger object.

`const parent = log.parent`

__Example:__

```js

const perj = require('perj')
const log = perj.create(options)
const child = log.child({ sessionId: '1234' })
child.parent.info('parent logging here!')

```

## Description

When using [[log.child]] to create a child logger, the new child logger will have a `log.parent` property set to the value of the parent logger object. This is a convenience property to help you access the parent logger.

## Examples

Here is a simple example of using the `log.level` property:

```js

const perj = require('perj')
const log = perj.create(options)
const child = log.child({ sessionId: '1234' })
child.parent.info('parent logging here!')

```
