Heroku is Awesome. Simple to setup and use.

These are two simple and must reads to know how to deploy a node app to heroku.

* https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction
* https://scotch.io/tutorials/how-to-deploy-a-node-js-app-to-heroku

As a summary, these are things we need to do.

* Sign up with heroku, if you don't have a login.
* Download heroku toolbelt and set it up. This provides a command line utility called heroku.
* Login with `heroku login` command.
* Setup the app using `heroku create` command. I used `heroku create make-me-hapi`. This creates a heroku remote in git. 
* Add what code needs to be deployed to the `master` branch.
* Run `git push heroku master`
* This will deploy the app to heroku.
* Access app. I get to use 'https://make-me-hapi.herokuapp.com/'

#### Issues i encountered when i deployed my app

* Application Error

When i tried to access my app, i got a wierd `Application error', View logs message.
To view logs, run `heroku logs --tail` and you will find the problem.

In my case, there were two issues.

* I had a hard coded port id specified. Each app runs in it's own process and has already a port id assigned to it. We need to use this portid on heroku. 

`var port = process.env.PORT || 9001;` and pass it to the connection. 

* Tell heroku to run the command `web = node index.js` by sepcifying a Procfile. If we don't do this, heroku will try to run npm start.

