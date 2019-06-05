[4.x API](https://expressjs.com/en/4x/api.html#router.param)
* router.param(name, callback)
* Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function. Although name is technically optional, using this method without it is deprecated starting with Express v4.11.0.
* Param callback functions are local to the router on which they are defined. They are not inherited by mounted apps or routers. Hence, param callbacks defined on router will be triggered only by route parameters defined on router routes.
* A param callback will be called only once in a request-response cycle, even if the parameter is matched in multiple routes, as shown in the following examples.


[Moongoose Middleware](https://mongoosejs.com/docs/middleware.html)
* Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions. Middleware is specified on the schema level and is useful for writing plugins.
* Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. Document middleware is supported for the following document functions. In document middleware functions, this refers to the document.
  * validate
  * save
  * remove
  * init (note: init hooks are synchronous)