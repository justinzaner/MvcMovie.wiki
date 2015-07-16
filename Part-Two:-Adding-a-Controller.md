Part Two: Adding a Controller

1) Explain the default route in an MVC application (controller, action, id). Give an example controller name, action name, and a parameter.

When the browser request to get some html returned from an MVC application, the route it will follow by default is to first look for the controller, then an action, and finally the ID. In our example, the default controller is "Home", the default action is "Index", and the default id is id = UrlParameter.Optional.

2) What are the default controller and action?

The default controller is "Home" and the default action is "Index".

3) What are two different ways to reach action methods with two or more parameters? Describe how you would use each.
The two different ways to reach action methods with two or more parameters are by using query strings and by route data. In the case of query strings, a question mark(?) is included in the query string, followed by parameters and user inputs (e.g. http://localhost:49514/HelloWorld/Welcome?name=Scott&numtimes=4). The MVC application then automatically maps the named parameters from  the query string to parameters in the method. In the case of route data, parameters are defined in the RegisterRoutes method, and then when the URL segment matches the route parameters it will follow those route paths.