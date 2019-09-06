## Socket.IO - 
allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.
This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels. 

## Default Namespace -

The default namespace **/** and it’s the one Socket.IO clients connect to by default, and the one the server listens to by default. The following namepace is identified by _**io.sockets**_ or **_io_**:

**`// the following two will emit to all the sockets connected to `/``**

**`io.sockets.emit('hi', 'everyone');`**

**`io.emit('hi', 'everyone'); // short form`**

Each namespace emits a connection event that receives each Socket instance as a parameter:

**`io.on('connection', function(socket){`**

  **`**socket.on('disconnect', function(){ });`**

**`**});`**

## Custom Namespaces -
To set up a custom namespace, you can call the of function on the server-side:

**`const nsp = io.of('/my-namespace');`**

**`nsp.on('connection', function(socket){`**

  **`console.log('someone connected');`**

**`});`**

**`nsp.emit('hi', 'everyone!');`**

On the client side, you tell Socket.IO client to connect to that namespace:

**`const socket = io('/my-namespace');`**

**Important note:** The namespace is an implementation detail of the Socket.IO protocol, and is not related to the actual URL of the underlying transport, which defaults to **/socket.io/….**
