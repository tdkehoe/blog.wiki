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

###HomeController

```
app.controller('HomeController', ["$scope", '$http', '$location', '$route', '$routeParams', function($scope, $http, $location, $route, $routeParams){
  $scope.message = "Connected";
  $http.get('http://localhost:8080/api/quotes/').then(function(response) { // INDEX
    $scope.quotes = response.data;
  }, function(response) {
    console.log("Invalid URL");
  });

  $scope.deleteQuote = function(quote) { // DESTROY
    console.log("Deleting quote!");
    console.log(quote._id);
    $http.delete('http://localhost:8080/api/quotes/' + quote._id).then(function(response){
      $route.reload();
    }, function(response) {
      console.log("Failed to reload page.");
    });
  }

  // Comments function
  $scope.newComment = function(quote) {
    var comment = {
      commentAuthor: quote.newComment.commentAuthor,
      commentText: quote.newComment.commentText,
      commentTimestamp: Date.now(),
    };
    var comments = quote.comments || [];
    comments.push(comment); // push comment to local $scope
    quote.newComment.commentAuthor = null; // needed to prevent autofilling fields
    quote.newComment.commentText = null; // needed to prevent autofilling fields
    quote.comments = comments; // saves new comment locally
    $http.put('http://localhost:8080/api/quotes/' + quote._id, quote).then(function(response) { // UPDATE
      $location.path( "/" );
      console.log("Comment added.");
    }, function(response) {
      console.log("Invalid URL");
    });
  }; // closes newComment
}]);
```

###NewController

```
app.controller('NewController', ["$scope", '$http', '$location', '$route', function($scope, $http, $location, $route){
  console.log("New controller");
  $scope.addQuote = function(quote){ // NEW
    var quote = {
      quoteText:  $scope.quote.quoteText,
      quoteAuthor: $scope.quote.quoteAuthor
    }
    $http.post('http://localhost:8080/api/quotes/', quote).then(function(response) {
      console.log("Quote added.");
      $location.path( "/" );
    }, function(response) {
      console.log("Invalid URL");
    });
  }
}]);
```

###ShowController

```
app.controller('ShowController', ["$scope", '$http', "$routeParams", function($scope, $http, $routeParams){
  console.log("Show controller");
  $http.get('http://localhost:8080/api/quotes/' + $routeParams.id).then(function(response) { // SHOW
    $scope.oneQuote = response.data;
    console.log(response.data);
  }, function(response) {
    console.log("Invalid URL");
  });
}]);
```

###EditController

```
app.controller('EditController', ["$scope", '$http', '$route', '$routeParams', '$location', function($scope, $http, $route, $routeParams, $location){
  console.log("Edit controller");
  $http.get('http://localhost:8080/api/quotes/' + $routeParams.id + '/edit/').then(function(response) { // EDIT
    $scope.editQuote = response.data;
    console.log(response.data);
  }, function(response) {
    console.log("Invalid URL");
  });

  $scope.updateQuote = function(quote) {
    console.log("Updating quote.");
    var quote = {
      quoteText:  $scope.quote.quoteText,
      quoteAuthor: $scope.quote.quoteAuthor
    };
    console.log($routeParams.id);
    $http.put('http://localhost:8080/api/quotes/' + $routeParams.id, quote).then(function(response) { // UPDATE
      $location.path( "/" );
      console.log("Quote updated.");
    }, function(response) {
      console.log("Invalid URL");
    });
  }
}]);
```

##Views

###home.html

```
<p>A MEAN stack CRUD database, using MongoDB, Express, Angular, and Node. Routes: INDEX, NEW, SHOW, EDIT, UPDATE, DESTROY. The Angular routes go to corresponding Express routes.</p>

<h2>INDEX, DESTROY</h2>

<a href="/#/new"><button>Add a new quote</button></a>

<hr>

  <div ng-repeat="quote in quotes">
    <div class="quoteText">
      <!-- <a ng-href="{{'api/swords/' + sword._id}}">{{sword.swordName}}</a></span> -->
      <a ng-href="/#/{{quote._id}}">{{quote.quoteText}}</a></div> <!--SHOW-->
    <div class="quoteAuthor">-- {{quote.quoteAuthor}}</div>
    <div>
      <a ng-href="/#/{{quote._id}}/edit"><button>Edit Quote</button></a>
      <button ng-click="deleteQuote(quote)">Delete Quote</button>
    </div>

    <span ng-click="showComments = !showComments">
      <ng-pluralize count="post.comments.length"
      when="{'0': '',
             'one': '1 comment',
             'other': '{} comments',
             'NaN': ''}">
      </ng-pluralize><br>
    </span>

    <!-- <td>at {{post.timestamp | date: 'h:mm a'}}</td> -->
    <!-- <td><button ng-click="upVote()" ng-init="$storage.posts.count = 0">Up</button><button ng-click="downVote()">Down</button><span>count: {{post.count}}</span></td> -->
    <span>Likes: {{quote.count}}</span></span>
    <span><button ng-click="quote.count = quote.count + 1" ng-init="quote.count = 0">Up</button>
    <button ng-click="quote.count = quote.count - 1">Down</button>

    <span>
      <form ng-submit="newComment(quote)">
        <input type="text" name="commentText" ng-model="quote.newComment.commentText">
        <input type="text" name="commentAuthor" ng-model="quote.newComment.commentAuthor">
        <input type="submit" value="Submit Comment"></input>
      </form>
    </span>

    <span ng-repeat="comment in quote.comments" ng-show="true">
      <span>{{comment.commentText}}</span> <span class='commentAuthor'>--{{comment.commentAuthor}}</span>
      <br>
    </span>

  <hr>
</div>
```



###show.html

```
<a ng-href="/#/"><p style="font-style: italic">Return to index route</p></a>

<h2>SHOW</h2>

<table>
<tr><td style="font-style: italic">Quote:</td><td>{{oneQuote.quoteText}}</td></tr>
<tr><td style="font-style: italic">Author:</td><td>{{oneQuote.quoteAuthor}}</td></tr>
</table>

<a ng-href="/#/{{oneQuote._id}}/edit"><h3><i>Edit Quote</i></h3></a>

```

###new.html

```
<a ng-href="/#/"><p style="font-style: italic">Return to index route</p></a>

<h2>NEW, CREATE</h2>
<p>Add a new quotation</p>

<p><a ng-href="https://walkingthefenceline.wordpress.com/2012/03/31/some-exceptional-quotes-from-russian-literature/">Russian literature quotes</a></p>
<p><a ng-href="http://www.goodreads.com/quotes/tag/russian-literature">More Russian literature quotes</a></p>
<p><a ng-href="http://thinkexist.com/quotes/top/nationality/russian/occupation/author/">More Russian literature quotes</a></p>

<form ng-submit="addQuote()" class='addQuote' name="newQuote">
  <label for="quoteText">Quote: </label>
    <input type="text" name="quoteText" ng-model="quote.quoteText" ng-minlength=25 ng-minlength=1000 required></label><br>
    <label for="quoteAuthor">Author: </label>
    <input type="text" name="quoteAuthor" ng-model="quote.quoteAuthor" required></label><br>
  <input type="submit" value="Add Quote"></input>
</form>

<div role="alert">
  <span class="error" ng-show="newQuote.quoteText.$error.minlength">
    Too short! This is Russian literature, not Raymond Carver!</span>
  <span class="error" ng-show="newQuote.quoteText.$error.maxlength">
    Too long!</span>
</div>

```

###edit.html

```
<a ng-href="/#/"><p style="font-style: italic">Return to index route</p></a>

<h2>EDIT, UPDATE</h2>

<div>Quote: {{editQuote.quoteText}}</div>
<div>Author: {{editQuote.quoteAuthor}}</div>

<form ng-submit="updateQuote()" class='updateQuote'>
  <label for="quoteText">Quote: </label>
    <input type="text" name="quoteText" ng-model="quote.quoteText" required></label><br>
  <label for="quoteAuthor">Author: </label>
    <input type="text" name="quoteAuthor" ng-model="quote.quoteAuthor" required></label><br>
  <input type="submit" value="Update Quote"></input>
</form>

```