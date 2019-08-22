Read
express router.param() middleware
mongoose middleware

Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions

Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware

Pre middleware functions are executed one after another, when each middleware calls next.

If you use next(), the next() call does not stop the rest of the code in your middleware function from executing. Use the early return pattern to prevent the rest of your middleware function from running when you call next().

