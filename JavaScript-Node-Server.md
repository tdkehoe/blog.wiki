To run a JavaScript program from the terminal:

    node app.js

To start a server, your _package.json_ should contain this script:

```
  "scripts": {
    "start": "nodemon --harmony app.js"
  },
```

You can then enter ```npm start``` in your terminal.