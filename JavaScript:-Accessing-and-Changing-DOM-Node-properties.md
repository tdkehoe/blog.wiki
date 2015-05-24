I figured out what the homework instructions were intended to say.

What is a DOM node?

A "node" is a point where branching occurs, the node being the central or connecting point of the branches. 

The DOM is a convention for representing HTML documents as a tree with branching elements. Each element in the DOM is a DOM node. Each DOM node is an object with a collection of properties.

We can set CSS styles from JavaScript by accessing DOM nodes and changing the properties associated with the DOM node. For example, to set the header text color as red and change "Hello" to "These squares are funky", we could code:

	var h1 = document.getElementsByTagName("h1");
	  h1[0].style.color = "red";
	  h1[0].innerHTML = "These squares are funky";
  
But what if we had hundreds of styles to set? Typing "document.getElementsBy..." etc. would become tedious. And remembering to use getElementsByClassName, getElementById, or getElementsByTagName is prone to errors, as you might use getElementById when you want to access an element by class. It'd be easier if we could just type:

	var h1 = $("h1");
	  h1[0].style.color = "red";
	  h1[0].innerHTML = "These squares are funky";
  
In other words, we want to type

	var h1 = $("h1");

and have it magically transformed into 

	var h1 = document.getElementsByTagName("h1");

That would both save typing and reduce errors.

1. Define a function called $ that takes one string as an argument. The one string can be a simple CSS selector (class, id, or element).

2. The function should determine if the selector is a class, id, or element selector.

3. The function should run either getElementsByClassName, getElementById, or getElementsByTagName (as appropriate).

4. Then the function should return.

The webpage should display the funky colored squares.

Additionally, if you console.log these elements you'll see

	console.log($('h1')); //[h1]

	console.log($(".square")); //[div.square, div.square, div.square]

	console.log($("#box")); //div#box