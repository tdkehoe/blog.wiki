#Two Directories
You need two directories, one for Express and one for Angular. The two apps are separate and communicate via an API.

```
mkdir angular-app
mkdir express-app
```

#GitHub, readme.md, npm init
Setup a GitHub repository and get the URL. Follow the GitHub commands and make a readme.md file. Test with

```
npm init -- yes
echo "node_modules" > .gitignore
grv
```

#Express App

```
npm install express --save
touch app.js
mkdir routes
cd routes
touch routes.js
cd ..
ls
```

You should see:

```
README.md
app.js
/node_modules
package.json
/routes/routes.js
```

##Express Dependencies

```
npm install --save body-parser cors express monk
```

In _package.json_ change _"main"_ from _"index.js"_ to _"app.js"_.

Add the GitHub repository to the _package.json_:

```
,
  "repository": {
    "type": "git",
    "url": "git@github.com:tdkehoe/express-angular-swords.git"
  }
```

Check that the _package.json_ looks like this:

```
{
  "name": "express-app",
  "version": "1.0.0",
  "description": "",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "TDK",
  "license": "ISC",
  "dependencies": {
    "body-parser": "^1.13.3",
    "cors": "^2.7.1",
    "express": "^4.13.3",
    "monk": "^1.0.1"
  },
  "repository": {
    "type": "git",
    "url": "git@github.com:tdkehoe/express-angular-swords.git"
  }
}
```


##Express App.js

Put this into _app.js_:

```
var express    = require('express');
var bodyParser = require('body-parser');
var routes = require('./routes/routes') // make semantic, e.g., var swords = require('./routes/swords')

var app = express();

var cors = require('cors')
app.use(cors())

app.use(bodyParser.urlencoded({ extended: true }));
app.use(bodyParser.json());

app.use('/api/routes', routes); // make semantic, e.g., app.use('/api/swords', swords);

app.listen(process.env.PORT || 8080);
console.log('Server started on localhost://8080');
```

##Express routes
In the routes file add:

```
var express = require('express');
var router = express.Router();
var db = require('monk')('localhost/quotes');
var Quotes = db.get('quotes');

module.exports = router
```


Test the server:

```
nodemon
```

You should get a console message and see "Cannot GET /" in the browser.

Add the seven CRUD routes (change _swords_ to your app):

```
router.get('/', function(req, res) {  // INDEX
  Swords.find({}, function(err, swords) {
    if (err) {
      res.send(err);
    }
    res.status(200).json(swords);
  })
});

router.post('/', function(req, res) { // CREATE
  Swords.insert(req.body, function(err, sword) {
    if (err) {
      res.send(err);
    }
    res.status(201).json(sword);
  });
})

router.get('/new', function(req, res){ // NEW
  // goes to forms page for user to enter a new sword
});

router.get('/:id', function(req, res) { //SHOW
  Swords.findOne({_id: req.params.id}, function(err, sword) {
    if (err) {
      res.send(err)
    }
    res.status(200).json(sword)
  })
})

router.get('/:id/edit', function(req, res){ // EDIT (identical to SHOW route)
  Swords.findOne({_id: req.params.id}, function(err, sword) {
    if (err) {
      res.send(err)
    }
    res.status(200).json(sword)
  })
});

router.put('/:id', function(req, res) { // UPDATE
  Swords.findAndModify({_id: req.params.id}, req.body, function(err, sword) {
    if (err) {
      throw err
    }
    res.json(req.body)
  })
})

router.delete('/:id', function(req, res) { //DESTROY
  Swords.remove({_id: req.params.id}, function(err, sword){
    if (err) {
      throw err;
    }
    res.status(204).json(sword);
  });
});
```


#Angular App

In the _angular_app_ directory, make these folders and files:

```
mkdir css
cd css
touch style.css
cd ..

mkdir javascript
cd javascript
mkdir controllers
cd controllers
touch HomeController.js
cd ..
mkdir routes
cd routes
touch routes.js
cd ..
mkdir services
cd ..

mkdir templates
cd templates
touch home.html
touch show.html
touch edit.html
cd ..

touch app.js
touch index.html
touch README.md
```

##README.md

```
express-app
nodemon
mongod

angular-app
http-server -c-1 -o  


test with Postman
GET http://localhost:8080/api/swords/
```

##index.html

```
<!DOCTYPE html>
<html lang="en" ng-app="QuotesApp">
  <head>
    <meta charset="UTF-8">
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.4.5/angular.js"></script>
    <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.5/angular-route.min.js"></script>
    <link rel="stylesheet" href="css/style.css">
    <title>Swords App</title>
  </head>
  <body>

    <div ng-view></div>

    <script type="text/javascript" src="app.js"></script>
    <script type="text/javascript" src="javascript/controllers/SwordsController.js"></script>
    <script type="text/javascript" src="javascript/routes/routes.js"></script>
  </body>
</html>
```

##app.js

```
var app = angular.module("SwordsApp", ['ngRoute']);
```

##Angular Routes

```
app.config(function($routeProvider){

  $routeProvider
  .when('/:id/edit', {
    templateUrl: 'templates/edit.html',
    controller: 'EditController'
  })
  .when('/:id', {
    templateUrl: 'templates/show.html',
    controller: 'ShowController'
  })
  .when('/', {
    templateUrl: 'templates/home.html',
    controller: 'HomeController'
  })
  .otherwise({ redirectTo: '/' });
});
```

##Controllers

```
app.controller('SwordsController', ["$scope", '$firebaseArray', '$http', '$location', '$route', '$routeParams', function($scope, $firebaseArray, $http, $location, $route, $routeParams){

$scope.message = "Connected";

  $http.get('http://localhost:8080/api/swords/').then(function(response) { // INDEX
    $scope.swords = response.data;
  }, function(response) {
    console.log("Invalid URL");
  });

  $scope.addSword = function(sword){ // NEW
    var sword = {
      swordName:  $scope.sword.swordName,
      swordOwner: $scope.sword.swordOwner
    }
    $http.post('http://localhost:8080/api/swords/', sword).then(function(response) {
      console.log("Sword added.");
      $route.reload();
    }, function(response) {
      console.log("Invalid URL");
    });
  }

  $scope.deleteSword = function(sword) { // DESTROY
    console.log("Deleting Sword!");
    console.log(sword._id);
    $http.delete('http://localhost:8080/api/swords/' + sword._id).then(function(response){
      $route.reload();
    }, function(response) {
      console.log("Failed to reload page.");
    });
  }

}]);

app.controller('ShowSwordController', ["$scope", '$http', "$routeParams", function($scope, $http, $routeParams){
  console.log("Show controller");
  $http.get('http://localhost:8080/api/swords/' + $routeParams.id).then(function(response) { // SHOW
    $scope.oneSword = response.data;
    console.log(response.data);
  }, function(response) {
    console.log("Invalid URL");
  });
}]);

app.controller('EditSwordController', ["$scope", '$http', '$route', '$routeParams', function($scope, $http, $route, $routeParams){
  console.log("Edit controller");
  $http.get('http://localhost:8080/api/swords/' + $routeParams.id + '/edit/').then(function(response) { // EDIT
    $scope.editSword = response.data;
    console.log(response.data);
  }, function(response) {
    console.log("Invalid URL");
  });

  $scope.updateSword = function(sword) {
    console.log("Updating sword.");
    var sword = {
      swordName:  $scope.sword.swordName,
      swordOwner: $scope.sword.swordOwner
    }
    $http.put('http://localhost:8080/api/swords/' + $routeParams.id, sword).then(function(response) { // UPDATE
      $route.reload();
      console.log("Sword updated.");
    }, function(response) {
      console.log("Invalid URL");
    });
  }

}]);

```

##show.html

```
<a ng-href="/#/"><p style="font-style: italic">Return to index route</p></a>

<h1>Show Sword</h1>

<table>
<tr><td style="font-style: italic">Sword Name:</td><td>{{oneSword.swordName}}</td></tr>
<tr><td style="font-style: italic">Sword Owner:</td><td>{{oneSword.swordOwner}}</td></tr>
</table>

<a ng-href="/#/{{oneSword._id}}/edit"><h3><i>Edit Sword</i></h3></a>
```

##edit.html

```
<a ng-href="/#/"><p style="font-style: italic">Return to index route</p></a>

<h1>Edit Sword</h1>

<div>Sword Name: {{editSword.swordName}}</div>
<div>Sword Owner: {{editSword.swordOwner}}</div>

<form ng-submit="updateSword()" class='upDateSword'>
  <label for="swordName">Sword Name: </label>
    <input type="text" name="swordName" ng-model="sword.swordName" required></label><br>
  <label for="swordOwner">Sword Owner: </label>
    <input type="text" name="swordOwner" ng-model="sword.swordOwner" required></label><br>
  <input type="submit" value="Update Sword"></input>
</form>
```
