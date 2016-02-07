Well, we have added a couple of simple routes/endpoints for our hapi application to serve.
These are
* '/'
* '/debug'

Straight away, we want to think about how to organize our code better.

This gives us a great insight into our code and how we think about it.

When we speak of clean code, we would always like to `think in terms of one thing at a time`, `separating concerns`, `identifying responsibilities` and `breaking things up` into `small components`. In that way, it is easy for us to 
* `focus on small things`
* add
* modify
* delete
* and test code. 

Also, we would like to be able to `think as generically as possible` so that if we are repeating ourselves over various projects, we would like to think about templating our code away and add new code seamlessly! :)

A great resource for some `clean code` concepts aggregated list is http://www.planetgeek.ch/wp-content/uploads/2013/06/Clean-Code-V2.pdf

So, continuing our pursuit of hapiness(which involves hapi and clean code), we can refactor our code to 
be a little better.

```js
var hapi = require('hapi');

var connectionOptions = {port : 9001};
var server = new hapi.Server();
server.connection(connectionOptions);

var routes = require('./routes.js');
server.route(routes);

function onStart(){
  console.log("Server has started! ", connectionOptions);
}

server.start(onStart);
```

There are no routes defined here. We have taken them out completely. The idea here is we have `resources`. Each resource responds to some path. We can keep these resources in their own separate file. We can then require all the resources of the application via a `routes` file and then just in the server code, just bring in all the routes thus composed and register them.

Our routes.js file would look something like this.

```js
var home = require('./resources/home/resource.js');
var debug = require('./resources/debug/resource.js');

var routes = [home, debug];

module.exports = routes;
``` 
And our home route definition object is now placed in a `resources/home/resource.js` and similarly our debug route definition is placed in a `resources/home/resource.js`. And they look like this.

``resources/home/resource.js``
```js
function handler (request, reply){
        console.log('A request to base route has been made');
        reply("Cause i'm happy!");
}

var home = {
    path : '/',
    handler : handler,
    method: 'GET'

};

module.exports = home;

```

`resources/debug/resource.js`
```js
function handler (request, reply){
        console.log('A request to debug route was made at : ',  new Date());
        reply(connectionOptions);
}

var debug = {
    path : '/debug',
    handler : handler,
    method: 'GET'

};


module.exports = debug;
```
We are feeling very happy now about ourselves. We run the server and it breaks.
Wait a second! We refactored our code but we introduced a new problem.

`connectionOptions` is a local variable declared in our server.js.

We cannot access it in a different file. That's a scope issue.

Fortunately, our route is a very interesting and specific route helping us understand the server
connection information.

We can access the `server` instance in our handler using `request.server` property.

And a nice `info` property is present when only one server connection is made.(In hapi, we can have multiple connections for one server instance. How cool is that!!).

We can access and send this property back.

All we need to do is change `reply(connectionOptions);` to

```js
reply(request.server.info);
```

On my local machine, i get this response.

```json
{"created":1435761007669,"started":1435761007683,"host":"smarryboyina","port":9001,"protocol":"http","id":"smarryboyina:4408:ibkv17p1","uri":"http://smarryboyina:9001","address":"0.0.0.0"}
```

Wow! Amazing! 

Let's refer to see what hapi has to say about request.server.info. http://hapijs.com/api#serverinfo

By observing the code, we have also developed a consistent way of organizing our resources. 
* All resources live in a resources directory.
* All resources live in their own folders and are named after the resource, example home and debug.
* Each resource directory has a resource.js file that exports a route definition object.

Let's say we have a new resource requirement that's described as 

```gerkhin
Given the server is up and running
When a request comes to the server's '/greeting/{user}' endpoint
Then we should serve the message "Yo! {user}" with a user specified
Then we should serve the message "Hi there! Sorry, what was your name again?" otherwise.
```

* We just add a new folder called `greeting` under the resources folder. 
* We add a resource file and define the route definition object inside it.
* We require the new file in the routes.js and it to the list of the routes.

```js
function handler (request, reply){
        var message = request.params.user ? "Yo! " + request.params.user : "Hi there! Sorry, what was your name again?"
        reply(message);
}

var greeting = {
    path : '/greeting/{user?}',
    handler : handler,
    method: 'GET'

};

module.exports = greeting;

```
and routes.js is modified up.


```js
var home = require('./resources/home/resource.js');
var debug = require('./resources/debug/resource.js');
var greeting = require('./resources/greeting/resource.js');

var routes = [home, debug, greeting];
module.exports = routes;
```
Now the application can serve up the new route. We can go and verify the expected behavior by hitting up
* http://localhost:9001/greeting  => responds with "Hi there! Sorry, what was your name again?"
* http://localhost:9001/greeting/hulk => responds with "Yo! hulk"

A bit of `hapi`-ness.

* We are looking at the `request` object's params. 
* We are asking the value of the `user` param that we have specified in the route's path.
* The convention is including the param in a {}
* We can have as many params as we want in a route `/route/{param1}/{param2}/...`
* The last param and only the last param can be optional. We can specify it as {param?}

We can refer to the hapijs docs here : http://hapijs.com/api#path-parameters

This is all good but we can see that whenever we have a new resource, we have to remember to add the route to the routes.js file. It would be way cool, if the routes.js file can just go read the directory structure and add the routes by itself. Then we need never touch routes.js file again. 

Let's try to psuedo represent what we want to do.

```sh
Find all the resource directories in the `resources` folder.
Grab the resource.js file using a require statement from each one of these.
Put those in an array.
Export the array.
```

In code, our new routes.js:

```js
var _ = require('lodash');

var utilities = require('./lib/utilities');

var resourceDirs = utilities.getDirectories('./resources');

var routes = _.map(resourceDirs, function(resourceDir){
    var routePath = './resources/' + resourceDir + '/resource.js';
    var route = require(routePath);
    return route;
});

module.exports = routes;

```

We have taken the responsibility of finding directory names and put it in a library file called utilities.

```js
var fs = require('fs'),
    path = require('path'),
    _ = require('lodash');

function getDirectories(srcpath) {
  function isDirectory(file) {
    return fs.statSync(path.join(srcpath, file)).isDirectory();
  }    
  return _.filter(fs.readdirSync(srcpath), isDirectory);
}

module.exports = {
    getDirectories : getDirectories
}
```

Awesomeness! When we run our app, we should see all our routes/endpoints behaving as they were before we refactored to better code organization.

