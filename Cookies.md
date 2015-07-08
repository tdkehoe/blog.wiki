```
var http = require('http'),
fs = require('fs');

var server = http.createServer(function(req, res) {
  console.log(req.headers['cookie']);
  var template = fs.readFileSync('./index.html');
  res.setHeader('Set-Cookie', ['bestDog=Sarge', 'dogsBestFriend=Turbo']);
  res.end(template);
})

server.listen(2001, function() {
  console.log("Server running on 2001.");
});
```

Don't send multiple _res.setHeader_, the last response will override something.