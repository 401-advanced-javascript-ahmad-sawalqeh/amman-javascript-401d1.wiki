# Data Modeling With NoSQL Databases

## What is NoSQL?

A “NoSQL” database is based on document storage. Document database puts all of that information into One Record that you can retrieve very quickly, having all of the data you want at your disposal.

### ORM - Object Relation Mapping
In other words, rules for Document databases. Mongoose is a Node library that makes it easy for developers to not only interface with a Mongo database, Mongoose provides 2 essential things to make this easy for you:

* Schema - the rules to structure your data
* CRUD methods (on steroids) to work easier with the data

A Mongoose “Schema”
```
const players = mongoose.Schema({
  name: { type: String, required: true },
  position: { type: String, required: true, uppercase: true, enum: ['P', 'C', '1B', '2B', '3B', 'SS', 'LF', 'RF', 'CF'] },
  throws: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },
  bats: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },
  team: { type: String, required: true },
});
```

### CRUD Methods (All return promises)
```
let newRecord = new schema(record);

    return newRecord.save();

    schema.findOneByIdAndDelete(id);

    schema(findById(id));
```

## Mongo DB Clients
***Running a local mongodb server*** `mongod --dbpath=[/PATH/TO/DATA/FOLDER]` <br>
The above command will start a mongo db server(once you have it installed). Replace /PATH/TO/DATA/FOLDER with the actual path on your computer where you want mongo to store its data.

### Accessing Mongo Data<br>
* **Command Line Client `mongo`**
The stock client is the easiest way to view and query your data, right from your terminal.

* **Compass Client**
Compass GUI Client is a slick graphical client to view your mongo data

* **IDE Plugins** - Both VSCode and Webstorm have plugins that let you work with your database right in the editor.

### Cloud Databases
There are a few alternatives to running Mongo locally for your web servers

* **MLab** - remotely hosted mongoDB systems. Easily setup a free database (or pay for more horsepower). Works great with Heroku
* **Atlas** - Cloud based, highly scalable Mongo DB
* **DynamoDB** - AWS NoSQL Database. Very highly scalable. Also provides a ‘mongoose’-like ORM called ‘dynamoose’
* **CosmosDB** - The Microsoft Azure equivalent for Atlas and Dynamo



