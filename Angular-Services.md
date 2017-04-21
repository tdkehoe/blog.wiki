`$scope` shares data between controllers and templates. It doesn't share data between controllers. To share data between controllers you use a _service_.

Angular has three types of services:
* **Factories** are the most often used service. They make lots of the same thing, i.e., every time you call the service you get another copy, all the same.
* **Service** use the new keyword and create a singleton service, i.e., a unique instance of the service.
* **Providers** do something with `.config`.

A basic factory looks like this:

`app.factory('bettyFactory', function() {`
  `console.log("Betty factory running!");`
  `bettyScope = 'betty';`
  `return bettyScope;`
`});`

