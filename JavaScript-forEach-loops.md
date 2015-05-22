My dad's cousin was a dairy farmer in Wisconsin. His barn had 24 milking stalls. Every morning and every evening he opened the gate from the pasture to the barn, and his well-trained cows walked into their stalls. Each cow knew which stall was hers. All he had to do was walk from stall to stall putting the milking machines onto each cow.

He notices one day that some stalls are empty. He wants to know how many cows he has. Rather then count his cows, he writes a JavaScript program to tell him how many cows he has:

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

#Alternative Implementation

    var myHerd = [true,  true,  true,  false,
      true,  true,  true,  true ,
      true,  false, true,  false,
      true,  false, false, true ,
      true,  true,  true,  true ,
      false, false, true,  true];

    var numCows = 0;

    myHerd.forEach(function(cow) {
        if (cow === true) {
            numCows++;
          }
    });

    console.log('My herd has ' + numCows + ' cows.');

