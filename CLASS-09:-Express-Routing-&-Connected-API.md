# **EXPRESS VOCAB **

**BENEFITS: More flexibility in defining our routes.**

* **express.Router()** - can be used multiple times to define groups of routes
* **app.use()** - applies the express.Router() to a section of a site
* **router.use()** - used to define middleware
* **.param()** - creates middleware that will run for a certain route parameter
* **app.route()** - a shortcut to the Router to define multiple requests on a route

**IMPORTANCE OF ORDER:** Everything will happen in the order that they appear. This means that if you place your middleware after a route, then the route will happen before the middleware and the request will end there. Your middleware will not run at that point.