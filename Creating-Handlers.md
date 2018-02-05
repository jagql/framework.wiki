# Create SQL Handler
Allows persistence to Postgres/MySQL via Sequelize

```js
const SQLStore = require('@coding-blocks/jsonapi-store-sequelize')
const debug = require('debug')('qbounty:sql')
const config = require('../../config')

const createHandler = () => new SQLStore(config.DATABASE_URI, {
    logging: debug
})

exports = module.exports = {
    createHandler
}
```

