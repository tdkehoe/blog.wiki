Functions have inputs and outputs. How to get data or values into a function and how to return output can seem puzzling.

My classmate Jenny Knuth says, "What happens in a function stays in a function." The next part of that sentence is "...except what you specify as the input and output."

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

Everything in code is symbolizing something else. The program starts at the last line. It says to print ("console.log") something. It's not saying to print "makeAcronym("My aunt Sally")":

    console.log("makeAcronym("My aunt Sally")");

It's saying to run the function _makeAcronym_ using the parameter (argument) _"My aunt Sally"_.