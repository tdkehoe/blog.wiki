Directories and files:

```
node_modules // optional
public
> js
>> controllers.js
>> module.js
>> routes.js
> partials
> sass // optional
> stylesheets
>> style.css
app.js
index.html
package.json // use npm init from command line
```

In _index.html_:

```
<html lang="en" ng-app="myApp">
  <head>
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.4.3/angular.js"> </script> 
    <script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/angularjs/1.4.3/angular-route.min.js"></script>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <div ng-view></div>
    <script type="text/javascript" src="app.js"></script>
    <script type="text/javascript" src="/js/controllers.js"></script>
    <script type="text/javascript" src="/js/routes.js"></script>
  </body>
</html>
```

The order of scripts is important. _app.js_ first, then _controllers.js_, then the rest.

_app.js_ is the Express file.

_module.js_ has

```
var app = angular.module("myApp", ['ngRoute', 'ngCoDependency']);
```

_controllers.js_ has:

```
app.controller('myController', function($scope){
    $scope.message = "Connected!";
  }, function(response) {
    $scope.message = "Invalid URL."
  });
});
```

_routes.js_ has:

```
app.config(function($routeProvider) {
    $routeProvider
      .when('/', {   // INDEX (GET), CREATE (POST)
        templateUrl: 'partials/home.html',
        controller: 'HomeController'
      })
      .when('/show/:id', { // SHOW (GET), UPDATE (PUT), and DESTROY (DELETE)
        templateUrl: 'partials/show.html',
        controller: 'ShowController'
      })
      .when('/new', { // NEW (GET)
        templateUrl: 'partials/new.html',
        controller: 'NewController'
      })
      .when('/show/:id/edit', { // EDIT (GET)
        templateUrl: 'partials/edit.html',
        controller: 'EditController'
      })
      .otherwise({
        templateUrl: 'partials/home.html',
        controller: 'HomeController'
      })
});
```