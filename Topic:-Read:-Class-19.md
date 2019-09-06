Read
Rooms and Namespaces
Remote Connections

I read the article, but since it was mostly code, I just reiterated it here:


when you 'namespace' your sockets, you are creating a new path 

// the following two will emit to all the sockets connected to `/`
io.sockets.emit('hi', 'everyone');
io.emit('hi', 'everyone'); // short form

Each namespace (socket) emits a connection event that receives instances as parameters 

Custom namespaces
To set up a custom namespace, you can call the of function on the server-side:

const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket){
  console.log('someone connected');
});
nsp.emit('hi', 'everyone!');
On the client side, you tell Socket.IO client to connect to that namespace:

const socket = io('/my-namespace');


