##Create a JavaScript Array

    var orcs = ['Orgoth', 'Blaroguhh', 'Mark'];

##Access a JavaScript Array

    console.log(orcs[0]);

A number is needed because arrays are numerical keys.

##Create a JavaScript Object

    var orcs = {name: 'Orgoth', 
            strength: '9001', 
              weapon: 'Bone ax'};

##Access a JavaScript Object, Dot Notation

    console.log(orcs.name);

    var orcName = orcs.name;
    console.log(orcName);

Because object keys are unique no number is needed.

##Access a JavaScript Object, Square Bracket Notation

    console.log(orcs['name']);
or
    var orcName = orcs['name'];
    console.log(orcName);

##Create a JavaScript Array of JavaScript Objects

var orcs = [

  { name: 'Orgoth',
    strength: 9001,
    weapons: ['Bone ax', 'Mace of Strength'] },

  { name: 'Blaroguhh',
    strength: 500,
    weapons: ['Cheeseburger', 'Spear of the Hut'] },

  { name: 'Mark',
    strength: 543,
    weapons: ['Ax of Defense', 'Dagger', 'Sword' ] }

  ];

##Create a JavaScript Array of JavaScript Objects

    console.log(orcs.weapons[0]);