```express --hbs --git```

Creates a new Express directory with Handlebars and _.gitignore_ (doesn't initialize Git).

```cd !$```

cd into the directory with the last word typed.

```npm install```

```git init```

```gst```

```git add -A```

```git commit -m "Initial commit"```

```npm install```


#Hiding Keys in .env 

Make .env directory.

```
KEY_NAME=rgwegthth
```

```
process.env.KEY_NAME
```

At the top of _app.js_ ```require('dotenv').load();```

```
npm install dotenv --save
```

heroku config