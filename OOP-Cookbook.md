#1. Check that Spec Is Hooked Up
From the project root directory, run 

```javascript
jasmine
```

Check that Jasmine runs and you get a big red F*. If not, check the path, etc. If you don't remember how to set up and use Jasmine see my tutorial [Jasmine-TDD](https://github.com/tdkehoe/blog/wiki/Jasmine-TDD).

#2. Constructor Arguments
In the _app.js_ file, if the Constructor function has an argument, define the variable as

```javascript
this.argument = argument;
```

_this_ specifies the scope of a variable. Here _this_ sets the scope of the variable to the Constructor function.

Don't do this:

```javascript
// don't do this
Constructor.argument = argument;
```

That will set the variable to Constructor, which will be a problem if you use _new_ with a different object name.


#3. Add More Properties and Methods

Look in _spec.js_ for properties and methods. Look for lines that start with _expect_, then the name of the new Constructor object, then the name of the property or method. Then if there are parentheses it's a method.

##Add Properties and Set Values
If there's a property in _spec.js_ add it to the Constructor in _app.js_, similar to above.

```javascript
// spec.js
expect(car.gallons).toEqual(0);

//app.js
var Car = function Car (mpg) {
  this.mpg = mpg;
  this.gallons = 0;
```

_toEqual_ is semantic, just change _toEqual_ to _=_ and change _car_ to _this.


##Add Methods
A method in _spec.js_ looks like this:

```javascript
expect(robot.position()).toEqual([0,0]);
```

This is not semantic. Don't do this:

```javascript
// don't do this in ECMA5
this.position = [0,0];
};
```

In ECMA5 you don't add the method to the Constructor function:

```javascript
// don't do this in ECMA5
this.method = function () {
};
```

In ECMA5 you use _prototype_ outside the Constructor function:

```javascript
Constructor.prototype.method = function() {
};
```

Calling _prototype_ enables prototypal inheritance. Putting methods in a Constructor function with _this_ causes problems with inheritance.

ECMA6 fixes this issue. In ECMA6 put methods in the Constructor.

#4. Return Methods vs. Mutator Methods

There are two types of methods: methods that return variables and methods that mutate variables.

Methods that don't call other methods are methods that return variables. Just make add Constructor.prototype.method returning the methods in _spec.js_.

```javascript
// spec.js
  it('starts off at position 0,0 and the battery power given', function () {
    var robot = new Robot(17);

    expect(robot.position()).toEqual([0,0]);

    expect(robot.battery()).toEqual(17);
  });

// app.js
Robot.prototype.position = function() {
  return this.robotPosition;
};

Robot.prototype.battery = function() {
  return this.startCharge;
};
```

A method that calls other methods may mutate variables, e.g., 

```javascript
// spec.js
  it("can move up", function () {
    var robot = new Robot(8);

    robot.moveUp();
    expect(robot.position()).toEqual([0, 1]);

    robot.moveUp();
    expect(robot.position()).toEqual([0, 2]);
  });

// app.js
Robot.prototype.moveUp = function() {
  this.robotPosition[1] = this.robotPosition[1] + 1;
  this.robotHistory.push("up");
};
```

Mutator methods don't return anything. There's no _return_ at the end. Mutator methods have JavaScript doing things to variables.

Put the return methods above the mutator methods.

What about this test:

```javascript
// spec.js
  it("can record their history", function () {
    robot = new Robot(8);

    expect(robot.history()).toEqual([]);

    robot.moveLeft();
    expect(robot.history()).toEqual(["left"]);

    robot.moveUp();
    expect(robot.history()).toEqual(["left", "up"]);
  });

//app.js
Robot.prototype.history = function() {
  return this.robotHistory;
};
```

This is a return method. ```expect(robot.history()).toEqual([]);``` is obviously a return method. ```robot.moveLeft();``` and ```robot.moveUp();``` are calling mutator methods we created in other tests, and don't require making a new mutator. Therefore this a return method.

#5. Many State Variables vs. Single State Variable with Algorithms

In between mutator methods and return methods there are state variables. State variables start with _this._.

A Constructor can have many state variables, or you can make a single state variable with algorithms to derive the other state variables. Many state variables are less abstract are easier to write, but increase the likelihood of bugs. A single state variable is more abstract and harder to conceptualize and write, but reduces bugs.

Start with many state variables, then refactor with a single state variable.

Start _properties (state variables) with an underscore when the state variable should be accessed via its method. The underscore indicates that it shouldn't be changed directly by other methods.

With many state variables the mutator methods need to update each variable separately. The return methods simply return the variables.

A single state variable is an object with many properties. The mutator methods change the variables. The return methods access a property from the object.

--
* The Big Red F Restaurant Group owns Jax Fish House, Zolo Grill, Centro, West End, and other noisy establishments.