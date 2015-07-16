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
    collection.find({},{},function(e,docs){
        var obj = {
          fromDB: docs,
          title: "This is a title of the page"
        }
        res.render('userlist', obj);
    });
});
```

The first line specifies that this is a router for GET requests from the browser when it tries to load _/userlist_.

The second line points _collection_ to a request to the database to get the collection _quotes_.

The third line does a _find_ operation on the collection we specified in the second line. The first argument is an empty object, which tells the database to return all documents (records) in the collection. The second argument is also an empty object, which tells the database to return all fields (instead of doing a _projection_ that limits the fields returned). These two empty objects could be left out, e.g., ```collection.find()```, except that we want to run a callback function so we need the two empty objects as placeholders before the callback function.




```res.render``` takes two arguments because it combines two items to create an HTML page. The first argument here is _'userlist'_, which is the file _userlist.hbs_ (How does Express know this?) The second argument here a data object. The data object provides values to 

Are Handlebars and npm hbs the same thing?