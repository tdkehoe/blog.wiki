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

The items in double curly braces are handlebars statements. They are _commands_ and _variables_. This page has four handlebars statements:

```{{#fromDB}}``` and it's closing statement ```{{/fromDB}}```.

```{{quote}}```

```{{_id}}```

The first Handlebars statement is a command. It links to the database, via Express middleware:

```{{#fromDB}}``` connects to _index.js_. _index.js_ includes the route _/userlist_:

The other two Handlebars statements are variables.

```
/* INDEX route. GET Userlist page. */
router.get('/userlist', function(req, res) {
    var db = req.db;
    var collection = db.get('quotes');
    collection.find({},{},function(e,docs){
        // render userlist.hbs
        var obj = {
          fromDB: docs,
          title: "This is a list of something"
        }
        res.render('userlist', obj);
    });
});
```

```res.render``` takes two arguments because it combines two items to create an HTML page. The first argument here is _'userlist'_, which is the file _userlist.hbs_ (How does Express know this?) The second argument here a data object. The data object provides values to 

Are Handlebars and npm hbs the same thing?