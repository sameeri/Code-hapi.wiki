### Routing in Web App. frameworks

Every modern web application framework, regardless the programming language, comes with the concept of `Routing`.

Routing is conceptually very easy.

The web application frameworks work off the `http` protocol.

In the internet architecture, most protocols are examples of `Client-Server` model.

Again, the client-server model is built on a request-response model.

The client sends a request. The server responds appropriately.

In the context of http, requests have endpoint identifiers, URLs, basically.

When a request to a certain end point comes, what action does the server need to take?

This is answered by the `Routing` sub-component of any web app. framework.

The routing framework enables a developer to specify `endpoints`. These are called `routes`.
Each route is specified to do something, some `action`. 

The `registration of routes` is usually done at application startup.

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
Given our server's up
When a request comes to the server's '/' endpoint
Then we should serve the text message "Cause, i'm happy!"
```

That might be the behavior we are trying to address.





