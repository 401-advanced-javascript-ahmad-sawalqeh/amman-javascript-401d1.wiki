# Express: Router Parameters
```
app.get('/places/:city', (req,res) => {
  // req.params.city is now a readable value
})
```
```
app.get('/places/:city', getZip, (req,res) => {
  // req.params.city is read from the param
  // req.body.zip was grafted onto the request object by the getZip middleware
})
```

We can also run middleware on every request
```
app.use(getZip)
```

## Sub Documents in Mongoose

Mongoose is a schema driven ORM, which gives us the opportunity to provide structure to our Mongo documents. With the addition of “Sub Documents”, Mongoose gives you the ability to take that a step further and use a schema to describe a deeper part of a data model. This can be useful when a document contains potentially a list of other documents. 

### mongoose middleware Types

Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware.In document middleware functions, this refers to the document.

* validate
* save
* remove
* updateOne
* deleteOne
* init (note: init hooks are synchronous)

Query middleware is supported for the following Model and Query functions. In query middleware functions, this refers to the query.

* count
* deleteMany
* deleteOne
* find
* findOne
* findOneAndDelete
* findOneAndRemove
* findOneAndUpdate
* remove
* update
* updateOne
* updateMany

















