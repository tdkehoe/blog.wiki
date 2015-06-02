A function that takes another function as an argument is a _high-order function_.

Suppose you are a coder in North Korea. Your job is to put a banner across every webpage extolling the greatness of the Supreme Leader. You could write this function:

    var longLiveKimJongUn = function() {
        console.log("Long Live Kim Jong-un!");
    }

Whenever the function is called, the banner is printed.

But you have an idea. You set up a query on the location of the user. If the user is in North Korea the banner says Long Live Kim Jong-un!" But if the user is in the free world the banner says "Help! I'm being held prisoner in North Korea and forced to write JavaScript!"

    var longLiveKimJongUn = function(callback) {
        callback();
    }

    var locationNorthKorea = function() {
        console.log("Long Live Kim Jong-un!");
    }

    var locationFreeWorld = function() {
        console.log("Help! I'm being held prisoner in North Korea and forced to write JavaScript!");
    }

    longLiveKimJongUn(locationNorthKorea);

The function _longLiveKimJongUn_ takes the location query as its parameter. The function runs _callback_, which selects which function to run (depending on the user's location). The nested function then prints the banner.

#Creating a forEach() Iterator

To save time writing iterators you create a function:

    var forEach = function(arr, callback) {
      for (var i = 0; i < arr.length; i++) {
          arr[i] = callback(arr[i]);
      }
      return arr;
    };

    var arr = [1,2,3,4];

    console.log (forEach(arr, function(item) { return item + 10 }));

    //[11, 12, 13, 14]

The _forEach()_ iterator replaces the input array with the manipulated output array. 

There are two functions. An anonymous function is nested inside the outer _forEach_ function. There are two _return_ statements because there are two functions, i.e., each function must have its own _return_ statement.

The _forEach_ function has two parameters. _arr_ is the array. The second argument is _callback_. _callback_ symbolizes or is replaced by the anonymous function.

The manipulation of each element is done in the anonymous function. This enables the user to easily change the manipulation, e.g., multiple by 10 instead of add 10.

In the _forEach_ function a _for_ loop iterates through the array replacing each element with a manipulated element. When the _for_ loop finishes, the manipulated array is returned.

The second _return_ statement, in the anonymous function, is needed to return a result to the outer _forEach_ function. Without the inner _return_ statment the results would be _[undefined, undefined, undefined, undefined]_.


To run _forEach()_ you must include as parameters an array _arr_ and a function. In the _forEach_ function the _callback_ parameter is replaced with the anonymous inner function, and the anonymous function's parameter _item_ is replaced with each element _arr[i]_.

This program is useful for seeing the results but it doesn't return an array so the results are difficult to use. The _map()_ method (below) is similar to _forEach()_ but returns an array. This _forEach()_ program can't pass out results because it has no _return_ statements. The results are passed out of the functions because the anonymous function includes _console.log_. _callback(arr[i])_ is always _undefined_.

#Creating a map() Iterator

     var map = function(arr, callback) {
        var results = [];
        for (var i = 0; i < arr.length; i++) {
            results.push(callback(arr[i]));
        }
        return results;
    };

    var arr = [1,2,3,4];

    console.log(map (arr, function(item) { return item * 10 }) );

_map()_ differs from forEach() in that it creates a second array with the results. 

First, we need to declare the second array (_results_). 

Next, _callback_ symbolizes the second (nested) function. The nested function is anonymous. You can think of its name as _callback_. In this case the anonymous function is _item * 10_, so _callback_ becomes _item * 10_.

_item_ is a parameter of the anonymous function. In the _map_ function _item_ is replaced by _arr[i].

Then we _push()_ the original elements, one by one, as modified by the _callback_ function into the new array _results_.

Then the array _results_ are returned.

Note the second _return_. There are two functions so two _returns_ are needed. The second _return_ assigns the value of _callback(arr[i])_ to _function(item) {return item * 10;}_. In other words, the new value (ten times the old value) replaces the anonymous function.

#Creating a filter() Iterator

    var filter = function(arr, callback) {
        var results = [];
        for (var i = 0; i < arr.length; i++) {
            if (callback(arr[i]) === true) {results.push(arr[i])};
        }
        return results;
    };

    var arr = [5,10,15,20];

    console.log(filter (arr, function(item) { return item > 10 }) );

This tests is each element of the array is greater than ten, which returns a boolean (true or false). If the value is true then the element is pushed to the second array _results_.

_if (callback(arr[i]) === true)_ can also be written _if (callback(arr[i]))_ (but is less readable).

#Creating a reduce() Iterator

    var reduce = function(arr, callback, start) {
      var reduced = 0;

      for (var i = start; i < arr.length; i++) {
         reduced += callback(arr[i-1], arr[i]);
      }
      return reduced;
    };

    // var arr = ["this ", "is ", "a ", "string"];

    var arr = [1,2,3,4];

    console.log(reduce (arr, function(prev, cur) { return prev + cur; }, 0) );


This adds all the elements of an array:

    [1,2,3,4] --> 10
    ["this ", "is ", "a ", "string"] --> this is a string

The _start_ (third) parameter sets the element on which the iterator starts. _1_ is the default. _0_ doesn't work because _arr[-1]_ doesn't exist.

The program doesn't work perfectly with strings because _0_ is concatenated to the start of the string. This could be fixed by checking for type and setting _reduced_ as _null_ for strings. There might be a better way to solve this problem.

The _+=_ operator adds each pass to the previous passes. However, this operator doesn't work if the variable _reduced_ starts as _null_ or _undefined_. Setting this variable at 0 fixes this problem.