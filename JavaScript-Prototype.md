#_this_

##Determine the rules that define _this_. 

Functions and objects are the yin and yang of JavaScript, or the masculine and feminine. Nesting objects on objects is easy. 

_this_ is an object that can access properties of an object within a prototype function. The context rules are that if _this_ is called outside a function it goes up the prototype chain to the environment, typically the window object. You can then access or set global properties. If _this_ is called inside a function then it goes to its prototype function and accesses properties of an object in the prototype function, i.e., the local properties.

##Design new examples that demonstrate the rules for _this_.




*2.  _apply_ includes an array as a parameter to pass values to the function. _call_ passes the values separated by commas, without an array. Otherwise they are identical. If your values are already in an array then use _apply_. If your values aren't already in an array then use _call_.

*3. _bind_ creates a new function, with an object in the function, and properties set in the object. You can then call the new function without referring to or going through the original function. The properties in the object in the original function can change without affecting the new function. Also you can run the new function on another object that was created as an instance of the original function, to make two instances of the function interact (with the bound properties persisting).

*4. _new_ indicates a _constructor_ to make objects. Constructors can make new objects that are instances of a prototype function, without two lines in the prototype function: 

    var object = {}
    ...
    return object;

Also you change _object.name = name_ to this.name = name_.

Also with a constructor you can put methods outside the prototype function by using _this_ to reference the prototype function.

*5. _this_ is useful to access properties of an object within a function.






Understand how to use modules.exports in your code
Understand how to use require() for
npm node modules
local modules
Articulate why TDD is useful
Understand TDD workflow (red, green, refactor)
Understand how to install and run Jasmine tests
Understand how to use jasmine utilities (it, describe, toEqual, not.toEqual, etc)
Learn how to use the new keyword to create instances of objects from constructor functions
Know how to articulate the prototype chain
Know the difference between a prototype object __proto__ and the prototype property on constructor functions
Essential Questions
What's the difference between require('./foo') and require('foo')?
What does the require()function return?
What is module.exports? Why is it useful?
What is a constructor function?
How does the new operator work?
What is a "prototype"?
What is the prototype property?
How does JavaScript know where to find methods on objects?