`doix-db-mongodb` is a plug in for the [doix](https://github.com/do-/node-doix) framework implementing an interface to [MongoDB](https://www.mongodb.com/).

# Usage
## Declaring a Connection Pool at the [Application](https://github.com/do-/node-doix/wiki/Application) Level

```js
module.exports = class extends Application {

  constructor (conf, logger) {				
    super ({
      logger,    
      pools: {
        mongo: new MongoDB ({...conf.mongodb, logger}),
        //...
      },
      //...
    },
    //...
  }
```

## Writing Data from a [Workflow](https://github.com/do-/node-doix?tab=readme-ov-file#the-workflow) Module

```js
await this.mongo.insertMany (collectionName, listOfDocuments)

await this.mongo.updateOne (collectionName, filter, singleDocument, options)

await this.mongo.bulkWrite (collectionName, listOfDocuments, options)
```