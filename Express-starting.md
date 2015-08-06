```express --hbs --git```

Creates a new Express directory with Handlebars and _.gitignore_ (doesn't initialize Git).


cd into the directory with the last word typed: ```cd !$```

Install Node modules and initialize git:

```
npm install

git init

gst

git add -A

git commit -m "Initial commit"
```



#Hiding Keys in .env 

Make .env directory.


```
KEY_NAME=rgwegthth

process.env.KEY_NAME
```

At the top of _app.js_:

```
require('dotenv').load();
```

then in the CLI:

```
npm install dotenv --save
```

Then set up Heroku:

```
heroku config
```