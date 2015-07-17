#Reading From the Database To a .HBS Template

Handlebars uses _templates_ that look like HTML files but end in _.hbs_. For example:

```
<div>
      <ul>
            {{#fromDB}}
            <li>{{quote}}</li>
            <form action="/userlist/{{_id}}/delete" method="POST">
                  <input class="delete-button" type="submit" name="delete" value="DELETE"></input>
            </form>
            {{/fromDB}}

      </ul>
</div>
```

The items in double curly braces are handlebars statements. They are _commands_ and _variables_. This page has two Handlebars commands and two handlebars variables:

The Handlebars commands are ```{{#fromDB}}``` and its closing statement ```{{/fromDB}}```.

The Handlebars variables are ```{{quote}}``` and ```{{_id}}```.

The Handlebars commands link to the database, via Express middleware. _index.js_ includes the route _/userlist_:

```
router.get('/userlist', function(req, res) {
    var collection = req.db.get('quotes');
    collection.find({}, {}, function(err, docs) {
        var obj = {
          fromDB: docs,
          title: "This is a title of the page"
        }
        res.render('userlist', obj);
    });
});
```

The first line specifies that this is a router for GET requests from the browser when loads _/userlist_.

The second line points the variable _collection_ to a request to the database to get the collection _quotes_.

The third line does a _find_ operation on the collection we specified in the second line. The first argument is an empty object, which tells the database to return all documents (records) in the collection. The second argument is also an empty object, which tells the database to return all fields (instead of doing a _projection_ that limits the fields returned). These two empty objects could be left out, e.g., ```collection.find()```, except that we want to run a callback function so we need the two empty objects as placeholders before the callback function.

The callback function in the third line has two parameters. The _err_ error parameter is unused. The _docs_ parameter is what the database returns. In MongoDB, _records_ are called _documents_ so an array of records can be called _docs_. The database returns an array of objects, with the data we requested.

The fourth line creates an object that we will call our _data object_. The data object contains the values we want Handlebars to insert the variables on our _.hbs_ page. 

On the fifth line, the first property is the _docs_ that came from the database. Here the key is called _fromDB_ to indicate that these are the _docs_ that came from the database.

You can put other things into the data object. On the sixth line we add a kadigan value to fill the Handlebars variable _{{title}}_ on the _.hbs_ page.

The last line of this route sends an HTTP _response_ that _renders_ an HTML page. ```res.render``` takes two arguments because it combines two items to create an HTML page. The first argument here is _'userlist'_, which is the file _userlist.hbs_ (How does Express know this?) The second argument is the data object. Handlebars is now able to fill its variables on _userlist.hbs_ with values from the database.

(Are Handlebars and npm hbs the same thing?)

Handlebars takes all variables and converts them to strings.

#Insert a New Document Into the Database From a .hbs Page

```
router.post('/addquote', function(req, res) {
    var quote = req.body.quote;
    var collection = req.db.get('quotes');
    collection.insert({"quote": quote}, function (err, doc) {
        if (err) {
            res.send("There was a problem adding the information to the database.");
        }
        else {
            res.redirect("/userlist"); // works with or without preceding slash
        }
    });
});
```

The first line specifies that this is a route with a POST request on the '/addquote' route, with a callback function taking HTML request and response as parameters.

The second line sets _quote_ as the _quote_ section of the HTTP request body.

The third line sets _collection_ as a HTTP request to the database collection 'quotes'.

The fourth line inserts data into our database collection. _quote_ is inserted into the field "quote". The callback function has two parameters. The first is the error, which we handle on the next few lines. The second parameter is the document we're inserting into, which we don't use.

The last line is a redirect. POST methods always end in redirects, not rendered pages, so that the user doesn't click the _Submit_ button twice and insert a second record. The redirect works with or without the slash ('userlist' and '/userlist' are the same).