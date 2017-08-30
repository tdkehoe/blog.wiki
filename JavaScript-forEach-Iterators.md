A dairy farmer has a barn with 24 milking stalls. Every morning and every evening he opens the gate from the pasture to the barn, and his well-trained cows walk into their stalls.

The farmer installs a sensor in each stall to sense if a cow is in the stall. He writes a JavaScript app to count the cows:

    var myHerd = [true,  true,  true,  false,
      true,  true,  true,  true ,
      true,  false, true,  false,
      true,  false, false, true ,
      true,  true,  true,  true ,
      false, false, true,  true];

    var numCows = 0;

    var countCows = function(cow) {
      if (cow === true) {
          numCows++;
        }
    };

    myHerd.forEach(countCows);
    console.log('My herd has ' + numCows + ' cows.');

The program starts by creating an array with 24 stalls. If a cow is in a stall, the value is _true_. An empty stall has a value of _false_. 

The program then creates a global variable _numCows_. This needs to be a global variable to be accessible by _console.log_. Watch out for the Chrome Dev Tools cache remembering variables. (How do you clear the cache?)

Next the program creates a function expression, naming the function variable _countCows_. The function is very simple. Then it checks if there's a cow in a stall, and if so, increments the number of cows.

Now the program puts it all together. The array _myHerd_ is given the method _forEach_, which runs the function on each item in the array. The function it runs is _countCows_.

Lastly console.log prints out the number of cows.

    My herd has 17 cows.

Easy, huh? The syntax for _forEach_ is nice and clear. But this doesn't work:

    console.log('My herd has ' + myHerd.forEach(countCows) + ' cows.');

This will print:

    My herd has undefined cows.

This is because _forEach_ always returns _undefined_.

# forEach in a Function

    var myHerd = [true,  true,  true,  false,
        true,  true,  true,  true ,
        true,  false, true,  false,
        true,  false, false, true ,
        true,  true,  true,  true ,
        false, false, true,  true];

    var numCows = 0;

    var countCows = function(myHerd) {
        myHerd.forEach(function(cow) {
          if (cow === true) numCows++;
        });
        return numCows;
    };

    var cows = countCows(myHerd);
    console.log('My herd has ' + cows + ' cows.');

Note that the two nested functions. The second (nested) function is needed to specify the function that the forEach runs. The _return value_ is outside the inner function.

A new variable _cows_ is declared to run the function, then is used in the printout. This variable isn't necessary but somehow makes the code more reliable.

## forEach Is a High Order Function

Note that this example has two functions in addition to the _forEach_ method. The named function _countCows_ take one parameter, the array. The _forEach_ method is nested in the named function. Inside the _forEach_ method is an anonymous function. The anonymous function is almost always used with _forEach_. The anonymous function takes three parameters: _element value_, _element index_, and the _array_ being traversed. In this case we specify the _element value_ (cow), leave the index empty (forEach will supply an iterator), and the array is specified via dot notation. However the following function doesn't work:

    var countCows = function(myHerd) {
        forEach(function(cow, i, myHerd) {
          if (cow === true) numCows++;
        });
        return numCows;
    };

_forEach_ must append an array via dot notation.

## Iterating Two Arrays With One forEach Method
This program inputs two arrays and outputs one object, with one array inserting the names and the second array inserting the values of the object.

    var array1 = [ "cat", "dog", "fish" ],
        array2 = [ "lion", "pointer", "trout" ],
      myObject = {};

    var animalMatch = function(array1, array2) {

        array1.forEach(function(ele, index) {

          myObject[ele] = array2[index];

        });
        return myObject;
    };

    animalMatch(array1, array2);
    console.log(myObject);

The "trick" is that the iterator of the forEach() method can be used to iterate through a second array. I.e., as the forEach is iterating through the first array it's also iterating through the second array. Set up the forEach() method as if it were only iterating through the first array, with the _ele_ variable accessing array1. Then add the second array to the function nested into the forEach method.

_console.log(ele)_ returns _cat_, _dog_, _fish_, i.e., iterates through array1.

Adding properties to an object is easy. For strings you just write _myObject["name"] = "value"_ 

What doesn't work is _myObject.array1[index] = array2[index];_. This doesn't work because forEach has already been told to iterate through array1, in the previous line: _array1.forEach(function(ele, index) {_. This is telling the forEach() method to iterate through array1, with the variable _ele_ standing in for each element of array1. The non-working code tries to tell the forEach() method to do what it's already been told.

_myObject.ele = array2[index];_ also doesn't work. It returns _Object {ele: "trout"}_. Dot notation treats the name as a string, not as a variable name, i.e., functionally the same as _myObject["ele"] = array2[index]_. The forEach() method iterates through the array, inserting the values from array2. But duplicate names aren't allowed, so only one property remains in the object, with the final value.

# every() and some()

Two methods are related to forEach():

* The _every()_ method tests whether all elements in the array pass the test implemented by the provided function.

* The _some()_ method tests whether some element in the array passes the test implemented by the provided function.