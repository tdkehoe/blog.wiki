JavaScript objects are the same as Ruby hashes. Some languages call these dictionaries.

Objects are collections of key-value pairs. That is, objects are pairs consisting of a key with a value. Similarly, Javascript arrays are also pairs of keys and values, but in arrays the keys are ordered numbers (0, 1, 2, etc.). In objects, keys are strings, not numbers.

But they're not called keys and values. They're called _properties_ and _methods_.

Methods (values) can be any datatype:

* strings
* numbers
* boolean (true, false)
* null
* undefined
* functions
* other objects? 

Properties (keys) must be unique. Creating a second property (key) with the same name will overwrite the value associated with the second property (key).

## Creating Objects
Objects can be created in four ways. First, decide whether you want to:

* Create the object, then add the properties (keys) and methods (values).
* Create the object at the same time as the properties (keys) and methods (values).

Next, decide whether you want to use:

* Literal notation
* Object constructor notation

### Object First, Properties and Methods Later; Literal Notation

    var hotel = {} //Curly braces!
    
    hotel.name = 'Quay';
    hotel.rooms = 40;
    hotel.booked = 25;

### Object With Properties and Methods; Literal Notation

    var hotel = {
      name: 'Quay',
      rooms: 40,
      booked: 25
    };

#Accessing Objects

#Adding Elements To an Object

#Removing Elements From an Object

