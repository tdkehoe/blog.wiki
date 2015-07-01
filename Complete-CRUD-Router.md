The CRUD app requires the following files:

```
app.js (server)
router.js
templates/directory/index.html
templates/directory/new.html
templates/directory/edit.html
public/style.css
```

The following Node modules must be installed. The ```--save``` flag adds the modules to the package.json, enabling you to give your app to someone else.

```
npm install routes --save
npm install monk --save
npm install qs --save
npm install mustache --save
npm install mime --save
```

The same files plus ```fs``` must be required in ```router.js```. (```fs``` doesn't need to be installed because it's part of Node.js.) 

```
var fs = require('fs'),
var routes = require('routes'),
var monk = require('monk'),
var qs = require('qs'),
var mustache = require('mustache'),
var mime = require('mime');
var routes = require('routes'),

