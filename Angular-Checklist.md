Directories and files:

```
node_modules // optional
public
> js
>> controllers.js
>> module.js
>> routes.js
> partials
> sass // optional
> stylesheets
>> style.css
app.js
index.html
package.json // use npm init from command line
```

In _index.html_:

```
<html lang="en" ng-app="myApp">
<head>
</head>
<body>
<div ng-view></div>
<script type="text/javascript" src="app.js"></script>
<script type="text/javascript" src="/js/controllers.js"></script>
<script type="text/javascript" src="/js/routes.js"></script>
</body>
</html>
```

The order of scripts is important. _app.js_ first, then _controllers.js_, then the rest.

