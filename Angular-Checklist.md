Directories and files:

```
> js
>> app.js
>> controllers.js
>> routes.js
> partials
>> home.html
index.html
style.css
.gitignore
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
    <script type="text/javascript" src="js/app.js"></script>
    <script type="text/javascript" src="js/controllers.js"></script>
    <script type="text/javascript" src="js/routes.js"></script>
  </body>
</html>
```

The order of scripts is important. _app.js_ first, then _controllers.js_, then the rest.

_app.js_ has

```
var app = angular.module("myApp", ['ngRoute', 'ngCoDependency']);
```

_controllers.js_ has:

```
app.controller('HomeController', function($scope){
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
      .when('/', { 
        templateUrl: 'partials/home.html',
        controller: 'HomeController'
      })
      .otherwise({
        templateUrl: 'partials/home.html',
        controller: 'HomeController'
      })
});
```

_home.html_ can have:

<p>Home page</p>

{{message}}


```
git init
```

To start the server:

```
http-server -c-1 -o  
```

A browser window should open to 

```
http://127.0.0.1:8080/
```