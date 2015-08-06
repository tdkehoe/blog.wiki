#Heroku Setup

Make a _.gitignore_ file.
Add _.env_ and _node_modules_ to _.gitignore_. (Don't put a / after _node_modules/_.)

###Procfile

Make a file named _Profile_ in the project root directory, with one line:

```
web: node app.js
```

###Configure package.json

This step may crash your Express server and may not be necessary.

```
"scripts": {
    "start": "node --harmony app.js",
    "dev": "nodemon --harmony app.js"
  },
```

###heroku create
Run ```heroku create``` from inside the root directory of your app.

If you want MongoDB run ```heroku addons:create mongolab``` from inside the root directory of your app.

Push to heroku master:

```
git init // if you didn't clone from GitHub
git add -A
git commit -m "Initial commit"
git push heroku master
```

Now run


```heroku open```


Heroku will tell the URL of your app. Open it and check it your app deployed.


###Push Changes To Heroku

Whenever you save changes to your files locally you must push to Heroku:

```
git add file.name
git commit -m "Changes"
git push origin master
```

#Environmental Variables

Set up a file _.env_. Put environmental variables here, such as:

```
MONGOLAB_URI=localhost/blog
SECRET='Q3UBzdH9GEfiRCTKbi5MTPyChpzXLsTD'
PORT=8800;
```

_.env_ is secure if it only exists on your computer, i.e., you don't upload it to Heroku. Put it in your .gitignore.


##Configure env variables

Set these environmental variables in Heroku.

```
process.env.PORT
install dotenv
process.env.MONGOLAB_URI
```

```
$ heroku config:set GITHUB_USERNAME=joesmith
Adding config vars and restarting myapp... done, v12
GITHUB_USERNAME: joesmith

$ heroku config
GITHUB_USERNAME: joesmith
OTHER_VAR:    production

$ heroku config:get GITHUB_USERNAME
joesmith

$ heroku config:unset GITHUB_USERNAME
Unsetting GITHUB_USERNAME and restarting myapp... done, v13
```


#Set Connection URI

```
require('dotenv').load();
var db = require('monk')(process.env.MONGOLAB_URI);
```

goes into _app.js_ or the routes file, but not both. It goes into the file where the database is accessed.
If you use ```var db = require('monk')('localhost/users');``` you don't need ```require('dotenv').load();```.










#Set Up MongoDB
run ```heroku addons:create mongolab``` from inside the root of your app

In _apps.js_ or your route include this line 

```var db = require('monk')(process.env.MONGOLAB_URI);```

above this line

```var app = express();```

Don't configure the environmental variable MONGOLAB_URI. This is set when you run ``heroku addons:create mongolab```. You can see this environmental variable  with this command: ```heroku config | grep MONGOLAB_URI```. There's no reason to change this or see it.

???How to access Mongo in Heroku???

#Heroku Logs

```heroku logs```

##Deploy

Commit all changes to git
Run git push heroku master
run heroku open when complete