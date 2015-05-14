Functions have inputs and outputs. How to get data or values into a function and how to return output can seem puzzling.

The following code takes a string ("My aunt Sally") and returns an acronym ("MAS").

    var makeAcronym = function(stringToSplit) {

      var          i = 0,
      arrayOfStrings = stringToSplit.split(' ');

      while (i < arrayOfStrings.length) {
          arrayOfStrings[i] = arrayOfStrings[i].charAt(0).toUpperCase();
          i++;
      }
      return arrayOfStrings.join('');
    };

    console.log(makeAcronym("My aunt Sally"));

The program starts at the last line. It says to print ("console.log") something. It's not saying to print "makeAcronym("My aunt Sally")":

    console.log("makeAcronym("My aunt Sally")");

It's saying to run the function _makeAcronym_ using the parameter (argument) _"My aunt Sally"_.

_**Everything in code is symbolizing something else.**_ _makeAcronym_ is replaced by the block of code between the curly brackets, in the function _makeAcronym_.

But how does the function input data? The function has an argument: _stringToSplit_. This argument is replaced by the argument _"My aunt Sally"_. Now our code looks like:

    var makeAcronym = function("My aunt Sally") {

      var          i = 0,
      arrayOfStrings = "My aunt Sally".split(' ');

      while (i < arrayOfStrings.length) {
          arrayOfStrings[i] = arrayOfStrings[i].charAt(0).toUpperCase();
          i++;
      }
      return arrayOfStrings.join('');
    };

That's how we get values into a function. But my classmate Jenny Knuth says, "What happens in a function stays in a function." How do we get values out of a function?

_return_ activates when the function finishes running. We can tell _return_ to output a value. In this case, an array is returned and before it's returned the method _join('')_ runs to concatenate the array. 

Where does _return_ send its values? It replaces _makeAcronym("My aunt Sally")_, i.e., the called function. Remember that a called function includes parentheses, i.e., _function()_. In other words, _function()_ is replaced by the returned value, and you don't have to think about what was in the parentheses, because the parentheses are part of the function.

The join() method replaces the array with a concatenated string, so the output is _MAS_.