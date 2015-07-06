Callback functions are asynchronous. Asynchronous code is executed after synchronous code. Synchronous code that is below asynchronous code will appear to execute out of order. Watch out for synchronous code that ends a thread, e.g, _return_ or _res.end_ 

Highlight synchronous and asynchronous commands.

#Unpack Abstractions
Unpack abstractions; abstract repetitive code.

Cannot read property 'fn' of undefined.
No route found.
Object on left of dot notation.

#Assume there's more than one bug

I couldn't get an edit page to update MongoDB. I checked the syntax for updates and saw that it takes two objects, one to identify the database record to be updated and a second for the updated record. I only had the second argument so I put in the first object. It didn't work. I then spent more than an hour formatting the object in different ways, without success. Then I noticed that I also had the route wrong. An edit page takes two HTTP requests, a GET to serve the edit page, and then a POST to send the user's edits to the database. The GET request was working so I thought the route was correct, but I didn't see that the POST route was incorrect. I fixed that and the page worked.

The lesson is that if you get stuck on a bug, look if there are any other bugs.