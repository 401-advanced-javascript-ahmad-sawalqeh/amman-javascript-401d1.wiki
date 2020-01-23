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
### `router.param(name, callback)`
Adds callback triggers to route parameters, where `name` is the name of the parameter and `callback` is the callback function.

* callback parameters:
1. `req`, the request object
1. `res`, the response object
1. `next`, indicating the next middleware function
1. The value of the `name` parameter
1. The name of the parameter
* can be used to load models, provide validation
* local to its defined router, not inherited
* called only once in a request-response cycle

## Sub Documents in Mongoose

Mongoose is a schema driven ORM, which gives us the opportunity to provide structure to our Mongo documents. With the addition of “Sub Documents”, Mongoose gives you the ability to take that a step further and use a schema to describe a deeper part of a data model. This can be useful when a document contains potentially a list of other documents. 

### mongoose middleware Types

Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware.In document middleware functions, this refers to the document.

* [validate](https://mongoosejs.com/docs/api/document.html#document_Document-validate)
* [save](https://mongoosejs.com/docs/api/model.html#model_Model-save)
* [remove](https://mongoosejs.com/docs/api/model.html#model_Model-remove)
* [updateOne](https://mongoosejs.com/docs/api/document.html#document_Document-updateOne)
* [deleteOne](https://mongoosejs.com/docs/api/model.html#model_Model-deleteOne)
* [init](https://mongoosejs.com/docs/api/document.html#document_Document-init)(note: init hooks are synchronous)

Query middleware is supported for the following Model and Query functions. In query middleware functions, this refers to the query.

* [count](https://mongoosejs.com/docs/api.html#query_Query-count)
* [deleteMany](https://mongoosejs.com/docs/api.html#query_Query-deleteMany)
* [deleteOne](https://mongoosejs.com/docs/api.html#query_Query-deleteOne)
* [find](https://mongoosejs.com/docs/api.html#query_Query-find)
* [findOne](https://mongoosejs.com/docs/api.html#query_Query-findOne)
* [findOneAndDelete](https://mongoosejs.com/docs/api.html#query_Query-findOneAndDelete)
* [findOneAndRemove](https://mongoosejs.com/docs/api.html#query_Query-findOneAndRemove)
* [findOneAndUpdate](https://mongoosejs.com/docs/api.html#query_Query-findOneAndUpdate)
* [remove](https://mongoosejs.com/docs/api.html#model_Model.remove)
* [update](https://mongoosejs.com/docs/api.html#query_Query-update)
* [updateOne](https://mongoosejs.com/docs/api.html#query_Query-updateOne)
* [updateMany](https://mongoosejs.com/docs/api.html#query_Query-updateMany)

















