JavaScript objects are the same as Ruby hashes. Some languages call these dictionaries.

Objects are collections of _name-value pairs_. Each name-value pair is _property_. That is, properties consist of a name with a value. Similarly, Javascript arrays are also pairs of names (or keys) and values, but in arrays the names are ordered numbers (0, 1, 2, etc.). In objects, names are strings, not numbers.

Values can be any datatype, such as strings, numbers, boolean, null, undefined, or symbol. Values can also be a function, in which case the property is called a _method_. A method is the same as a named function.

Names must be unique. Creating a second property with the same name as another property will overwrite the value associated with the first instance of the name.

# Creating Objects

A object can be created in several ways:

    var myCar = new Object(); //Parentheses!

    var myCar = {} //Curly braces!

An object can also be created at the same time as its properties (below).

##Dot Notation

    var myCar = new Object(); //Parentheses!
    myCar.make = "Ford";
    myCar.model = "Mustang";
    myCar.year = 1969;

or 

    var myCar = {} //Curly braces!
    myCar.make = "Ford";
    myCar.model = "Mustang";
    myCar.year = 1969;

In the first property, _make_ is the name and _"Ford"_ is the value.

##Square Brackets Notation

    var myCar = new Object();
    myCar["make"] = "Ford";
    myCar["model"] = "Mustang";
    myCar["year"] = 1969;

or

    var myCar = {
    myCar["make"] = "Ford";
    myCar["model"] = "Mustang";
    myCar["year"] = 1969;
    }

Note that quotation marks are used around the names. Note also that square brackets are used, which is confusing if you associate square brackets with arrays.

##Constructor Notation

    var myCar = {
    make = "Ford";
    model = "Mustang";
    year = 1969;
    }

This is usually the clearest way to create objects.

#Accessing Objects

##Dot Notation
You access the properties of an object with _dot-notation_:

    myCar.make = "Ford";
    myCar.model = "Mustang";
    myCar.year = 1969;

##Square Brackets Notation
_Square bracket notation_ is more reliable, for example, you can use a name with a space, e.g., "My name".

#Adding Elements To an Object

#Removing Elements From an Object

