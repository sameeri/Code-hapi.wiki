### Routing in Web App. frameworks

Every modern web application framework, regardless the programming language, comes with the concept of `Routing`.

Routing is conceptually very easy.

The web application frameworks work off the `http` protocol.

In the internet architecture, most protocols are examples of `Client-Server` model.

Again, the client-server model is built on a `request-response` model.

The client sends a request. The server responds appropriately.

In the context of http, requests have endpoint identifiers, URLs, basically.

When a request to a certain end point comes, what action does the server need to take?

This is answered by the `Routing` sub-component of any web app. framework.

The routing framework enables a developer to specify `endpoints`. These are called `routes`.
Each route is specified to do something, some `action`. 

The `registration of routes` is usually done at `application startup`.

When the app. actually starts it knows, what routes it is going to serve and what to do in each case.

The routes, the corresponding actions are stored in a global object. This may be referred to as the `route table`.

The route table, based on the framework used, maybe exposed globally, application wide.

To sum up:
* Every modern web application framework has a routing framework as one of it's subcomponents.
* Developers specify endpoints and what actions to take when a request comes to a specific endpoint.
* Routes are registered at application startup.
* All routes are stored in a routing table (some data structure), and this table might be available application wide.

### Routing in hapijs

Let's add a route to serve up. 

We shall refer to http://hapijs.com/api#route-configuration for reference.

Routes can be configured/registered using the `route` method of the server.

You pass in a `route registration` object. Pretty Simple!

The route configuration object can take in 5 properties.

|property|use|
|--------|---|
|path|Define endpoint|
|method|Define which http verb(s) this endpoint may support|
|handler|Define action code. When request comes in who will handle the request|
|config|Define a configuration object, specifying additional route options|
|vhost|Define a specific host to limit serving requests|

Let's create a basic route. A default/base/home route.

```gerkhin
Given the server is up and running
When a request comes to the server's '/' endpoint
Then we should serve the text message "Cause, i'm happy!"
```

That might be the behavior we are trying to address.

We can build upon our existing server code and define a new `route configuration object` and `register` it using the `route` method of the server instance.

```js
var hapi = require('hapi');

var server = new hapi.Server();

var connectionOptions = {port : 9001};

server.connection(connectionOptions);

function onStart(){
  console.log("Server has started! ", connectionOptions);
}

server.route({
    path : '/',
    handler : function (request, reply){
        console.log('A request to base route has been made');
        reply("Cause i'm happy!");
    },
    method: 'GET'

});

server.start(onStart);

```

```sh
$ node index.js
Server has started!  { port: 9001 }
```

Now, when we hit up the URL : http://localhost:9001, since we have defined a route in our application
that serves up as the base `/`, it will respond with the text "Cause i'm happy!". And in the server log,
we can see "A request to base route has been made" being logged each time we hit this route.

Awesomeness.

Again, as `clean code practitioners`, we would like to `refactor` our code, now that
the behavior/functionality is in place.

We can bring out the route object as a variable and pass it in.

This way, we can maybe tomorrow, move these route definitions to different files as the application grows.

Some niceties in life!

```js

var hapi = require('hapi');
var server = new hapi.Server();
var connectionOptions = {port : 9001};
server.connection(connectionOptions);

function onStart(){
  console.log("Server has started! ", connectionOptions);
}

var homeRoute = {
    path : '/',
    handler : function homeHandler (request, reply){
        console.log('A request to base route has been made');
        reply("Cause i'm happy!");
    },
    method: 'GET'

};

server.route(homeRoute);

server.start(onStart);

```

The application behavior shouldn't change because of our refactoring. We didn't change the code functionality at all. We just organized our code in a little different fashion foreseeing future changes. 

Maybe, the next day we walk in, we have a new business requirement such as

```gerkhin
Given the server is up and running
When i go to the '/debug' route
Then i should see the server connection configuration information
```

Now it's easy to add this route and the necessary behavior. Just before starting up, we can adding this code.

```js
var debugRoute = {
    path : '/debug',
    handler : function debugHandler (request, reply){
        console.log('A request to debug route has been made');
        reply(connectionOptions);
    },
    method: 'GET'

};
server.route(debugRoute);
```

Now when we run our server, we should be able to hit the http://localhost:9001/debug URL
and we should see {"port":9001} as the response. Good deal!

A question quickly comes to my mind. 

Instead of passing one route object at a time and registering it
can we pass an array of route objects to the route method?

Well, to know this we can go ahead an try it out?

```js

var homeRoute = {
    path : '/',
    handler : function homeHandler (request, reply){
        console.log('A request to base route has been made');
        reply("Cause i'm happy!");
    },
    method: 'GET'

};

var debugRoute = {
    path : '/debug',
    handler : function debugHandler (request, reply){
        console.log('A request to debug route was made at : ',  new Date());
        reply(connectionOptions);
    },
    method: 'GET'

};
server.route([homeRoute, debugRoute]);
```
So we pass in an array and call the route method only once and not individually for each route here.

It seems to work! That's great. 

Just to make sure, i changed my log message in the debug handler method as

```js
console.log('A request to debug route was made at : ',  new Date());
```

This is a great beginning in our understanding of `hapi.js` as a web application framework.

To sum up:

* We require hapi
* Create a server instance off the `Server` constructor function.
* Configure the server's connection information using an object
* Define routes
* Register routes
* Start the server




