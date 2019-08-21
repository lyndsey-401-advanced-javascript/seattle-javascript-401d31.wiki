Read
using express routing;
express routing

Instead of app. method- now we are using ROUTER.

Router provides us with route API functions like .use .get and .param.

Routing refers to how an application’s endpoints (URIs) respond to client requests.

Routing methods (app.get, etc) specify a callback or handler function called when the application receives a request to the specified route endpoint. 

With multiple callback functions, it is important to specify next() to handoff control to the proceeding function. 

Route parameters are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the req.params object, with the name of the route parameter specified in the path as their respective keys.
e.g. 
Route path: /users/:userId/books/:bookId
Request URL: http://localhost:3000/users/34/books/8989
req.params: { "userId": "34", "bookId": "8989" }

app.get('/users/:userId/books/:bookId', function (req, res) {
  res.send(req.params)
})