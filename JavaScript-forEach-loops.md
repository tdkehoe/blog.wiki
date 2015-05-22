My dad's cousin was a dairy farmer in Wisconsin. His barn had 24 milking stalls. Every morning and every evening he opened the gate from the pasture to the barn, and his well-trained cows walked into their stalls. Each cow knew which stall was hers. All he had to do was walk from stall to stall putting the milking machines onto each cow.

He notices one day that some stalls are empty. He wants to know how many cows he has. Rather then count his cows, he writes a JavaScript program to tell him how many cows he has:

    var myHerd = [true,  true,  true,  false,
      true,  true,  true,  true ,
      true,  false, true,  false,
      true,  false, false, true ,
      true,  true,  true,  true ,
      false, false, true,  true];

    var countCows = function(cow) {
      var numCows = 0;
      
      if (cow === true) {
          numCows++;
        }
    };

    myHerd.forEach(countCows);

    console.log('My herd has ' + numCows + ' cows.');

The program starts by creating an array with 24 stalls. If a cow is in a stall, the value is _true_. An empty stall has a value of _false_. 

Next the program creates a function expression, naming the function variable _countCows_. The function is very simple. It creates a local variable for the number of cows. Then it checks if there's a cow in a stall, and if so, increments the number of cows.

Now the program puts it all together. The array _myHerd_ is given the method _forEach_, which runs the function on each item in the array. The function it runs is _countCows_.

Lastly console.log prints out the number of cows.

    My herd has 17 cows.

Easy, huh? The syntax for _forEach_ is nice and clear. But this doesn't work:

    console.log('My herd has ' + myHerd.forEach(countCows) + ' cows.');

This will print:

    My herd has undefined cows.

This is because _forEach_ always returns _undefined_.

Note also that the local variable _numCows_ (the output) was accessible from outside the function.

Note also that this also works:

    console.log('My herd has ' + numCows + ' cows.');
    myHerd.forEach(countCows);

I have no idea why _numCows_ is 17 instead of 0 **before** _forEach_ runs.