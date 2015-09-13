#Two Directories
Make a root directory for the project. cd into the project root directory and set up two directories, one for Express and one for Angular. The two apps are separate and communicate via an API.

```unix
mkdir express-app
mkdir angular-app
```

#GitHub, readme.md, npm init
In the root directory, set up a GitHub repository and get the URL. Follow the GitHub commands and make a readme.md file. 

Test with:

```unix
grv
```

#Express App

In the Express directory:

```unix
npm init
```

Change "entry point" to _app.js_.
Add the git repository.

```unix
echo "node_modules" > .gitignore
npm install express --save
touch app.js
mkdir routes
cd routes
touch routes.js
cd ..
ls
```

You should see in the _express_ directory:

```unix
app.js
/node_modules
package.json
/routes/routes.js
```

##Express Dependencies

```unix
npm install --save body-parser cors monk
```

If you didn't set this when installing express, in _package.json_ change _"main"_ from _"index.js"_ to _"app.js"_, and add the GitHub repository:

```javascript
,
  "repository": {
    "type": "git",
    "url": "git@github.com:tdkehoe/express-angular-swords.git"
  }
```

Check that the _package.json_ looks like this:

```javascript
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

```javascript
var express    = require('express');
var bodyParser = require('body-parser');
var routes = require('./routes/routes') // make semantic, e.g., var swords = require('./routes/swords')

var app = express();

var cors = require('cors');
app.use(cors());

app.use(bodyParser.urlencoded({ extended: true }));
app.use(bodyParser.json());

app.use('/api/routes', routes); // make semantic, e.g., app.use('/api/swords', swords);

app.listen(process.env.PORT || 8080);
console.log('Server started on localhost://8080');
```

Line 3 must match the path to the routes file. E.g., if the routes are in

```unix
/javascript/routes/routes.js
```

then line 3 must include

```javascript
'./routes/routes'
```

The "javascript/" and ".js" are left off.

_module.exports = app_ at the end seems to be optional.


##Express routes
In the routes file add:

```javascript
var express = require('express');
var router = express.Router();
var db = require('monk')('localhost/quotes'); // make semantic
var Quotes = db.get('quotes'); // make semantic

module.exports = router;
```


Start the Express server:

```unix
nodemon
```

You should get a console message and see "Cannot GET /" in the browser.

###Seven CRUD routes

Add the seven CRUD routes to _routes.js_ (change _swords_ to your app) above _module.exports = router;_:

```javascript
router.get('/', function(req, res) {  // INDEX
  Swords.find({}, function(err, swords) {
    if (err) {
      res.send(err);
    }
    res.status(200).json(swords); // OK
  })
});

router.post('/', function(req, res) { // CREATE
  Swords.insert(req.body, function(err, sword) {
    if (err) {
      res.send(err);
    }
    res.status(201).json(sword); // Created
  });
})

router.get('/new', function(req, res){ // NEW
  // goes to forms page for user to enter a new item
  // this route isn't needed in Express because it 
  // doesn't get any data from the database
  // just use a href anchor in Angular to go to the forms page
});

router.get('/:id', function(req, res) { //SHOW
  Swords.findOne({_id: req.params.id}, function(err, sword) {
    if (err) {
      res.send(err);
    }
    res.status(200).json(sword); // OK
  })
})

router.get('/:id/edit', function(req, res){ // EDIT (identical to SHOW route)
  Swords.findOne({_id: req.params.id}, function(err, sword) {
    if (err) {
      res.send(err)
    }
    res.status(200).json(sword) // OK
  })
});

router.put('/:id', function(req, res) { // UPDATE
  Swords.findAndModify({_id: req.params.id}, req.body, function(err, sword) {
    if (err) {
      throw err;
    }
    res.json(req.body);
  })
})

router.delete('/:id', function(req, res) { //DESTROY
  Swords.remove({_id: req.params.id}, function(err, sword){
    if (err) {
      throw err;
    }
    res.status(204).json(sword); // No Content
  });
});
```

###Test Routes with Postman

Start mongod. Start mongo. Create a new database by switching to it:

```mongo
use swords
```

Check that the Express server is up.

From the Chrome browser open Postman. Test each route. After each successful test write "// tested" at the end of the route.


INDEX GET:

```javascript
GET http://localhost:8080/api/swords
```

Expected response: 

```javascript
[]
```

INDEX POST:

```javascript
POST http://localhost:8080/api/swords
```

Click _Body_, check _x-www-form-urlencoded_, and enter a key and a value. Expected response:

```javascript
{
  "Sword Name": "Skofnung",
  "Sword Owner": "Hrólf Kracki",
  "_id": "54875u4tytuyt0thfo"
}
```

SHOW GET

```javascript
GET http://localhost:8080/api/swords/54875u4tytuyt0thfo
```

Expected response:

```javascript
{
  "_id": "54875u4tytuyt0thfo", 
  "Sword Name": "Skofnung",
  "Sword Owner": "Hrólf Kracki"
}
```

EDIT GET

```javascript
GET http://localhost:8080/api/swords/54875u4tytuyt0thfo/edit
```

Expected response (identical to GET SHOW):

```javascript
{
  "_id": "54875u4tytuyt0thfo", 
  "Sword Name": "Skofnung",
  "Sword Owner": "Hrólf Kracki"
}
```

UPDATE PUT

```javascript
GET http://localhost:8080/api/swords/54875u4tytuyt0thfo
```

Change the key and value. Expected response:

```javascript
{
  "Sword Name": "Legbiter",
  "Sword Owner": "Magnus Barelegs"
}
```

DESTROY


```javascript
DELETE http://localhost:8080/api/swords/54875u4tytuyt0thfo
GET http://localhost:8080/api/swords
```

Expected response: 

```javascript
[]
```

When Express is working with Postman, commit to GitHib. Now you can set up Angular.

#Angular App

In the _angular_app_ directory, make two files:

```unix
touch app.js
touch index.html
```

##index.html

Check the latest Angular version at https://angular.org in the blue _Download_ button.

```html
<!DOCTYPE html>
<html lang="en" ng-app="SwordsApp">
  <head>
    <meta charset="UTF-8">
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.4.5/angular.js"></script>
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.4.5/angular-route.js"></script>
    <title>Swords App</title>
  </head>
  <body>

    <h1>Historical Swords</h1>

    <script type="text/javascript" src="app.js"></script>
  </body>
</html>
```

##app.js

```javascript
var app = angular.module("SwordsApp", ['ngRoute']);
```

###Test Angular

From _angular-app_ start the Angular server:

```unix
http-server -c-1 -o
```

In the browser you should see your _index.html_ page.

Now you can add the rest of Angular.

##Angular Directory Structure

Make these folders and files:

```unix
mkdir css
cd css
touch style.css
cd ..
```

Add the link to the stylesheet to _index.html_.

```html
<link rel="stylesheet" href="css/style.css">
```

Test and continue.


```unix
mkdir javascript
cd javascript

mkdir controllers
cd controllers
touch HomeController.js
touch NewController.js
touch ShowController.js
touch EditController.js
cd ..

mkdir routes
cd routes
touch routes.js
cd ..

mkdir templates
cd templates
touch home.html
touch new.html
touch show.html
touch edit.html
cd ..
```


Test and continue.

You should see these folders and files in _angular-app_:


```unix
app.js
css/style.css
index.html
javascript/controllers/EditController.js
javascript/controllers/HomeController.js
javascript/controllers/NewController.js
javascript/controllers/ShowController.js
javascript/routes/routes.js
javascript/services
javascript/templates/edit.html
javascript/templates/home.html
javascript/templates/new.html
javascript/templates/show.html
```

##README.md

```javascript
express-app
nodemon
mongod

angular-app
http-server -c-1 -o  

test with Postman
GET http://localhost:8080/api/swords/
```

Commit to GitHub.


##Angular Routes

A CRUD app with four views needs four routes and four controllers.

The order of the routes matters. The SHOW route must be at the bottom, as it catches the other routes.

```javascript
app.config(function($routeProvider) {

  $routeProvider
  .when('/', { // INDEX
    templateUrl: 'javascript/templates/home.html',
    controller: 'HomeController'
  })
  .when('/new', { // must be above '/:id' otherwise it'll think that the ID is 'new'
    templateUrl: 'javascript/templates/new.html', // NEW
    controller: 'NewController'
  })
  .when('/:id/edit', { // UPDATE
    templateUrl: 'javascript/templates/edit.html',
    controller: 'EditController'
  })
  .when('/:id', { // SHOW
    templateUrl: 'javascript/templates/show.html',
    controller: 'ShowController'
  })
  .otherwise({ redirectTo: '/' });
});

```

Test each route and commit to GitHub.


## Test Controllers

Set up each controller with just:

```javascript
app.controller('HomeController', ['$scope', function($scope) {
  $scope.message = "Connected";
}]);
```

and in each view set up:

```html
<h1>Home/New/Show/Edit</h1>

{{message}}
```

Test each route and you should see the header and "Connected!", except the EDIT route should show the SHOW page. Commit to GitHub.

##Connecting Angular to Express

Each CRUD route in Angular requires three components: a route, a controller, and a view.

###Angular CREATE Route

This route puts new data into the database.

Set up _new.html_ with one form to send two pieces of data:

```html
<form ng-submit="addQuote()" name="newQuote">
  <label for="quoteText">Quote: </label>
    <input type="text" name="quoteText" ng-model="quote.quoteText" />
  <label for="quoteAuthor">Author: </label>
    <input type="text" name="quoteAuthor" ng-model="quote.quoteAuthor" />
</form>
```

_ng-submit_ and _name_ must be different.

To send data to the controller you must use _ng-submit_, not _ng-click_.

Set up _NewController.html_ to send the two pieces of data to Express:


```javascript
app.controller('NewController', ["$scope", '$http', '$location', function($scope, $http, $location){
  console.log("New controller");
  $scope.addQuote = function(quote){
    var quote = {
      quoteText:  $scope.quote.quoteText,
      quoteAuthor: $scope.quote.quoteAuthor,
      likes: 0
    }
    $http.post('http://localhost:8080/api/quotes/', quote).then(function(response) { // NEW
      console.log("Quote added.");
      $location.path( "/" );
    }, function(response) {
      console.log("Invalid URL");
    });
  }
}]);
```

Now use Postman with a GET request to see if the data made it to MongoDB. If so, commit to GitHub.

###Angular INDEX Route

This route displays the data in _home.html_.

Set up _HomeController.js_:


```javascript
app.controller('HomeController', ['$scope', '$http', function($scope, $http){
  console.log("Home controller.");
  $http.get('http://localhost:8080/api/quotes/').then(function(response) { // INDEX
    $scope.quotes = response.data;
  }, function(response) {
    console.log("Invalid URL");
  });
}]);
```

Now display the data in _home.html_:

```html
<div ng-repeat="quote in quotes">
    <div>{{quote.quoteText}}</div>
    <div>{{quote.quoteAuthor}}</div>
</div>
```

If your data displays then Angular is working with Express and MongoDB.

###Angular NEW Route

The NEW route takes the user to _new.html_. No Angular controller or Express route is needed because no data is fetched from the database. All you need is an anchor link in _home.html_:

```html
<a href="/#/new"><button>Add a new sword</button></a>
```


###Angular SHOW Route

The SHOW route shows one record from the database.


In _ShowController.js_:

```javascript
app.controller('ShowController', ['$scope', '$http', '$routeParams', function($scope, $http, $routeParams) {
  console.log("Show controller.");
  $http.get('http://localhost:8080/api/gOverflow/' + $routeParams.id).then(function(response) { // SHOW
    $scope.oneSword = response.data;
  }, function(response) {
    console.log("Invalid URL");
  });
```

In _show.html_:

```html
Sword: {{oneSword.swordName}}<br />
Owner: {{oneSword.swordOwner}}
```

In _home.html_ add an anchor link so that the user can click a sword and go to the show page for that sword:

```html
<a ng-href="/#/{{sword._id}}">{{sword.swordName}}</a>
```

This will put the sword ID into the URL of the SHOW page, e.g., 

```html
http://127.0.0.1:8081/#/55f47954dcdfb09a1c058883
```


###Angular EDIT Route

The EDIT route takes the user to _edit.html_.

In _EditController.js_:

```javascript
app.controller('EditController', ["$scope", '$http', '$routeParams', function($scope, $http, $routeParams){
  console.log("Edit controller");
  $http.get('http://localhost:8080/api/swords/' + $routeParams.id + '/edit/').then(function(response) { // EDIT
    $scope.editSword = response.data;
    console.log(response.data);
  }, function(response) {
    console.log("Invalid URL");
  });
}]);
```

_edit.html_ displays the data and forms to edit the data:

```html
<form ng-submit="updateSword()">
  <div><span>Sword:</span> {{editSword.swordName}}</div>
  <label for="editSword">Edit Sword: </label>
    <input type="text" name="editSword" ng-model="sword.swordName"></label><br>
  <div><span>Owner:</span> {{editSword.swordOwner}}</div>
  <label for="swordOwner">Edit Owner: </label>
    <input type="text" name="swordOwner" ng-model="sword.swordOwner"></label><br>
  <input type="submit" value="Update Sword"></input>
</form>
```



###Angular UPDATE Route


###Angular DESTROY Route



##Adding Comments




##Build Out the Views


Now start building the _home.html_ and other views from the wireframes. Add controller functions as needed.


###HomeController

```
app.controller('HomeController', ['$scope', '$http', '$location', '$route', '$routeParams', function($scope, $http, $location, $route, $routeParams){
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

  $scope.upLike = function(quote) {
    console.log("Liked!");
    console.log(quote);
    var likes = quote.likes || 0;
    quote.likes += 1;
    console.log(likes);
    $http.put('http://localhost:8080/api/quotes/' + quote._id, quote).then(function(response) { // UPDATE
      console.log("Upliked.");
    }, function(response) {
      console.log("Invalid URL");
    });
  }

  $scope.downLike = function(quote) {
    console.log("Not liked!");
    console.log(quote);
    var likes = quote.likes || 0;
    quote.likes -= 1;
    console.log(likes);
    $http.put('http://localhost:8080/api/quotes/' + quote._id, quote).then(function(response) { // UPDATE
      console.log("Downliked.");
    }, function(response) {
      console.log("Invalid URL");
    });
  }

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

  $scope.deleteComment = function(quote, comment) {
    var index = quote.comments.indexOf(comment);
    quote.comments.splice(index, 1);
    $http.put('http://localhost:8080/api/quotes/' + quote._id, quote).then(function(response) { // UPDATE
      $location.path( "/" );
      console.log("Comment deleted.");
    }, function(response) {
      console.log("Invalid URL");
    });
  } // closes deleteComment

}]);
```

###NewController

```
app.controller('NewController', ["$scope", '$http', '$location', '$route', function($scope, $http, $location, $route){
  console.log("New controller");
  $scope.addQuote = function(quote){ // NEW
    var quote = {
      quoteText:  $scope.quote.quoteText,
      quoteAuthor: $scope.quote.quoteAuthor,
      likes: 0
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
app.controller('ShowController', ['$scope', '$http', '$location', '$route', '$routeParams', function($scope, $http, $location, $route, $routeParams){
  console.log("Show controller");
  $http.get('http://localhost:8080/api/quotes/' + $routeParams.id).then(function(response) { // SHOW
    $scope.oneQuote = response.data;
    console.log(response.data);
  }, function(response) {
    console.log("Invalid URL");
  });

  $scope.upLike = function(quote) {
    console.log("Liked!");
    console.log(quote);
    var likes = quote.likes || 0;
    quote.likes += 1;
    console.log(likes);
    $http.put('http://localhost:8080/api/quotes/' + quote._id, quote).then(function(response) { // UPDATE
      console.log("Upliked.");
    }, function(response) {
      console.log("Invalid URL");
    });
  }

  $scope.downLike = function(quote) {
    console.log("Not liked!");
    console.log(quote);
    var likes = quote.likes || 0;
    quote.likes -= 1;
    console.log(likes);
    $http.put('http://localhost:8080/api/quotes/' + quote._id, quote).then(function(response) { // UPDATE
      console.log("Downliked.");
    }, function(response) {
      console.log("Invalid URL");
    });
  }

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
      console.log("Comment added.");
    }, function(response) {
      console.log("Invalid URL");
    });
  }; // closes newComment

  $scope.deleteComment = function(quote, comment) {
    console.log("Deleting comment.")
    console.log(comment);
    console.log(quote);
    var index = quote.comments.indexOf(comment);
    quote.comments.splice(index, 1);
    $http.put('http://localhost:8080/api/quotes/' + quote._id, quote).then(function(response) { // UPDATE
      console.log("Comment deleted.");
    }, function(response) {
      console.log("Invalid URL");
    });
  } // closes deleteComment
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
<p class="mean">A MEAN stack CRUD database, using MongoDB, Express, Angular, and Node. Routes: INDEX, NEW, SHOW, EDIT, UPDATE, DESTROY. The Angular routes connect to corresponding Express routes.</p>

<img class="audrey" ng-src="http://blog.syracuse.com/shelflife/2008/09/anna.jpg" alt="Audrey Hepburn in 'War and Peace' (1955)" />

<h2>INDEX, DESTROY</h2>

<a href="/#/new"><button class="addQuoteButton">Add a new quote</button></a>

<p></p>

<div ng-repeat="quote in quotes">
  <div class="quoteBox">
    <div class="quoteText">
      <!-- <a ng-href="{{'api/swords/' + sword._id}}">{{sword.swordName}}</a></span> -->
      <a ng-href="/#/{{quote._id}}">{{quote.quoteText}}</a></div> <!--SHOW-->
    <div class="quoteAuthor">-- {{quote.quoteAuthor}}<br>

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

    <span>Likes: {{quote.likes}}</span></span>
    <form ng-submit="upLike(quote)">
      <input type="submit" value="Up"<</input>
    </form>
    <form ng-submit="downLike(quote)">
      <input type="submit" value="Down"<</input>
    </form>

    <form ng-submit="newComment(quote)">
      <input type="text" name="commentText" ng-model="quote.newComment.commentText">
      <input type="text" name="commentAuthor" ng-model="quote.newComment.commentAuthor">
      <input type="submit" value="Submit Comment"></input>
    </form>

    <div ng-repeat="comment in quote.comments" class=comment>
      <table>
        <tr>
          <td width=50>
            &nbsp;
          </td>
          <td width=400 class=commentBox>
            <span class='commentText'>{{comment.commentText}}</span> <span class='commentAuthor'>--{{comment.commentAuthor}}</span>
          </td>
          <td width=10>
            &nbsp;
          </td>
          <td>
            <form ng-submit="deleteComment(quote, comment)">
              <input type="submit" value="Delete Comment"></input>
            </form>
          </td>

        </tr>
      </table>
    </div>

  </div>
  <p>
</div>
```



###show.html

```
<a ng-href="/#/"><p style="font-style: italic">Return to index route</p></a>

<h2>SHOW</h2>

<table>
  <tr><td style="font-style: italic">Quote:</td><td>{{oneQuote.quoteText}}</td></tr>
  <tr><td style="font-style: italic">Author:</td><td>{{oneQuote.quoteAuthor}}</td></tr>

  <tr ng-show="oneQuote.comments">
    <td style="font-style: italic">Comments:</td>
    <td>
      <table ng-repeat="comment in oneQuote.comments" class=comment>
        <tr>
          <td width=400 class=commentBox>
            <span class='commentText'>{{comment.commentText}}</span> <span class='commentAuthor'>--{{comment.commentAuthor}}</span>
          </td>
          <td width=10>
            &nbsp;
          </td>
          <td>
            <form ng-submit="deleteComment(oneQuote, comment)">
              <input type="submit" value="Delete Comment"></input>
            </form>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

<span>Likes: {{oneQuote.likes}}</span></span>
<form ng-submit="upLike(oneQuote)">
  <input type="submit" value="Up"<</input>
</form>
<form ng-submit="downLike(oneQuote)">
  <input type="submit" value="Down"<</input>
</form>

<form ng-submit="newComment(oneQuote)">
  <input type="text" name="commentText" ng-model="oneQuote.newComment.commentText">
  <input type="text" name="commentAuthor" ng-model="oneQuote.newComment.commentAuthor">
  <input type="submit" value="Submit Comment"></input>
</form>

<a ng-href="/#/{{oneQuote._id}}/edit"><h3><i>Edit Quote</i></h3></a>

```

###new.html

```
<a ng-href="/#/"><p style="font-style: italic">Return to index route</p></a>

<h2>NEW, CREATE</h2>
<p>Add a new quotation</p>

<p><a target="_blank" ng-href="https://walkingthefenceline.wordpress.com/2012/03/31/some-exceptional-quotes-from-russian-literature/">Russian literature quotes</a></p>
<p><a target="_blank" ng-href="http://www.goodreads.com/quotes/tag/russian-literature">More Russian literature quotes</a></p>
<p><a target="_blank" ng-href="http://thinkexist.com/quotes/top/nationality/russian/occupation/author/">More Russian literature quotes</a></p>

<form ng-submit="addQuote()" name="newQuote">
  <label for="quoteText">Quote: </label>
    <input type="text" name="quoteText" ng-model="quote.quoteText" ng-minlength=25 ng-minlength=1000 class="editField" required></label><br>
    <label for="quoteAuthor">Author: </label>
    <input type="text" name="quoteAuthor" ng-model="quote.quoteAuthor" class="editField" required></label><br>
  <input type="submit" value="Add Quote"></input>
</form>

<div role="alert" class="tooShort">
  <span class="error" ng-show="newQuote.quoteText.$error.minlength">
    Too short! This is Russian literature, not Raymond Carver!</span>
  <span class="error" ng-show="newQuote.quoteText.$error.maxlength">
    Too long!</span>
</div>

```

The input forms must have labels (except the submit input).

In the form, the ng-submit= and name= must be different.

ng-submit must be used, not ng-click, if you're passing data to $scope.

###edit.html

```
<a ng-href="/#/"><p style="font-style: italic">Return to index route</p></a>

<h2>EDIT, UPDATE</h2>

<form ng-submit="updateQuote()" class='updateQuote'>
  <div><span class="edit">Quote:</span> {{editQuote.quoteText}}</div>
  <label for="quoteText" class="edit">Updated Quote: </label>
    <input type="text" name="quoteText" ng-model="quote.quoteText" class="editField" required></label><br>
  <div><span class="edit">Author:</span> {{editQuote.quoteAuthor}}</div>
  <label for="quoteAuthor" class="edit">Updated Author: </label>
    <input type="text" name="quoteAuthor" ng-model="quote.quoteAuthor" class="editField" required></label><br>
  <input type="submit" value="Update Quote"></input>
</form>

```