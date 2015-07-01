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
```

The _index.html_ page has no links except to routes. The router has a route to _/public/*_ to anything in the _/public/_ directory can be linked, including _/public/style.css_. Remember to include the leading _/_. Why?

To use *mustache*:

_Tags_ are enclosed in double curly-braces (mustaches).

A _section_ or _block_ starts with a _#_ and ends with a _/_.

What's the difference between a tag and a section?

On the _index.html_ page make with two forms, each with one input. Both inputs are _type=submit_. 

One input has a value of _Update_, with its _form action=_ going to _'/bands/{{_id}/delete'_ and _method="POST"_

Is there a convention that get and post are lower case on HTML pages and upper case in routers?

The other input has a value of _Destroy_, with its _form action=_ going to _'/bands/{{_id}}/edit'_ and _method="GET"_.




the other _Destroy_.

On the _index.html_ page use these mustache tags to symbolize database fields:

```
{{_id}}
{{name}}
```

Make a mustache section for bands:

```
{{#bands}
...
{{/bands}}
```

The _new.html_ and _edit.html_ pages are similar. Each has a form



To run the app, from the home directory, in different tabs: 

```
npm start
mongod
```

Open browser to specified port.



