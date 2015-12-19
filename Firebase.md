#Learn Firebase By Breaking Things
#Make an AngularFire CRUD App with Firebase and Angular

#What's a CRUD app?

A [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) app uses a database to persist data. It includes four operations:

* _CREATE_: You can make a new record. This route is a called _NEW_.
* _READ_: You can view one record (the _SHOW_ route) or all records (the _INDEX_ route).
* _UPDATE_: You can view, edit, and update a record. This route is called _EDIT_.
* _DESTROY_: You can delete a record. This route is called _DESTROY_.

A CRUD app is a simple exercise for learning many aspects of databases.

#Why Firebase and AngularFire?

In another tutorial I explained how to make a CRUD app using the MEAN stack: MongoDB, Express, Angular, and Node.





In _index.html_:

```javascript
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.4.6/angular.js"></script>
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.4.6/angular-route.js"></script>
<script src="https://cdn.firebase.com/js/client/2.2.1/firebase.js"></script>
<script src="https://cdn.firebase.com/libs/angularfire/1.0.0/angularfire.min.js"></script>
```

Latest version of Angular and angular-route: [https://angularjs.org/](https://angularjs.org/).

Latest version of Firebase: [https://www.firebase.com/docs/web/changelog.html](https://www.firebase.com/docs/web/changelog.html).

Latest version of angularfire: [https://github.com/firebase/angularfire/releases](https://github.com/firebase/angularfire/releases).
