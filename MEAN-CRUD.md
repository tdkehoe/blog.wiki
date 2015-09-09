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

#Install Express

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

#Express Dependencies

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


#Express App.js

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

#Express routes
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

Add a homepage route (change _swords_ to your app):

```
router.get('/', function(req, res) {  // INDEX
  Swords.find({}, function(err, swords) {
    if (err) {
      res.send(err);
    }
    res.status(200).json(swords);
  })
}); // tested
```


#Angular App
