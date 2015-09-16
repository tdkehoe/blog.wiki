#Check that Spec Is Hooked Up
From the project root directory, run 

```javascript
jasmine
```

Check that Jasmine runs and you get a big red F. If not, check the path, etc.

#Constructor Properties
In the _app.js_ file, if the Constructor function has a parameter, define the variable as

```javascript
this.parameter = parameter;
```

Don't do this:

```javascript
// don't do this
Constructor.parameter = parameter;
```

_this_ is a kadigan or placeholder for new Constructor names. It enables flexible naming of new objects.


#Add More Properties and Methods

Look in _spec.js_ for properties and methods. Look for lines that start with _expect_, then the name of the new Constructor object, then the name of the property or method.

##Add Properties
If there's a property in _spec.js_ add it to the Constructor in _app.js_, similar to above.

##Add Methods
If there's a method in _spec.js_ add it to _app.js_. Don't add it to the Constructor function:

```javascript
// don't do this
this.method = function () {
};
```

Use a _protptype_ outside the Constructor function:

```javascript
Constructor.prototype.method = function() {
};
```

Calling _prototype_ enables prototypal inheritance. Putting methods in a Constructor function with _this_ cuases problems with inheritance.



If there are parentheses then it's a method.