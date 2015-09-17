#Check that Spec Is Hooked Up
From the project root directory, run 

```javascript
jasmine
```

Check that Jasmine runs and you get a big red F*. If not, check the path, etc. If you don't remember how to set up and use Jasmine see my tutorial [Jasmine-TDD](https://github.com/tdkehoe/blog/wiki/Jasmine-TDD).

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

Look in _spec.js_ for properties and methods. Look for lines that start with _expect_, then the name of the new Constructor object, then the name of the property or method. Then if there are parentheses it's a method.

##Add Properties
If there's a property in _spec.js_ add it to the Constructor in _app.js_, similar to above.

##Add Methods
If there's a method in _spec.js_ add it to _app.js_. Don't add it to the Constructor function:

```javascript
// don't do this in ECMA5
this.method = function () {
};
```

Use _prototype_ outside the Constructor function:

```javascript
Constructor.prototype.method = function() {
};
```

Calling _prototype_ enables prototypal inheritance. Putting methods in a Constructor function with _this_ causes problems with inheritance.

ECMA6 fixes this issue. In ECMA6 put methods in the Constructor.

#Set Values of Variables and Methods

If there are variables and methods in _spec.js_ then set their values in _app.js_.

##Set Variable Values
In _app.js_ set variables in the Constructor function with the values in _spec.js_. 
With variables _toEqual_ means _=_:

```javascript
// spec.js
expect(car.gallons).toEqual(0);

// app.js
var Car = function Car (mpg) {
  this.mpg = mpg;
  this.gallons = 0;
};
```

##Set Method Values
In _app.js_ set methods in the Constructor function with the values in _spec.js_.

With variables _toEqual_ means _toReturn_.

If a new Constructor object is declared in _spec.js_, look for a value passed in as an argument. This sets the value of properties in the Constructor function in _app.js_. In Constructor.prototype.method just return the property:

```javascript
// spec.js
var robot = new Robot(17);

expect(robot.battery()).toEqual(17);

// app.js
var Robot = function (startCharge) {
  this.startCharge = startCharge;
};

Robot.prototype.battery = function() {
  return this.startCharge;
};
```

If _spec.js_ expects a method to return a value that's not passed in as an argument, set the value on a property in the Constructor. Make a new name for the variable to avoid confusion with the method name:

```javascript
_spec.js_
var robot = new Robot(17);

expect(robot.position()).toEqual([0,0]);

_app.js_

var Robot = function (startCharge) {
  this.startCharge = startCharge;
  this.robotPosition = [0,0];
};

Robot.prototype.position = function() {
  return this.robotPosition;
};
```

#Two Types of Methods (Jeff Deans's Talk)

There are two types of methods: methods that return things and methods that mutate things.

Methods that return things can be identified visually by chaining a dot (e.g., returns an object), or is part of an expression, e.g., an type of, delete, etc.

An assignment operator indicates a method that mutates things, e.,g., =. When it's not obvious that a method returns a value, it likely mutates something.

In between a method that mutates something and a method that returns something there's usually a state variable such as an object or an array of objects. The state variable usually starts with _this._.

A Constructor can have many state variables vs. one state variable with algorthms to derive the other state variables. Many state variables are less abstract are easier to write, but increase the likelihood of bugs. A single state variable is more abstract and harder to conceptualize and write, but reduces bugs.

Start _properties (state variables) with an underscore when the state variable should be accessed via its method. The underscore indicates that it shouldn't be changed directly by other methods.

--
* The Big Red F Restaurant Group owns Jax Fish House, Zolo Grill, Centro, West End, and other noisy establishments.