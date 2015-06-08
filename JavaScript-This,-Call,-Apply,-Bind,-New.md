*1.  _this_ is an object that can access properties of an object within a prototype function. The context rules are that if _this_ is called outside a function it goes up the prototype chain to the environment, typically the window object. You can then access or set global properties. If _this_ is called inside a function then it goes to its prototype function and accesses properties of an object in the prototype function, i.e., the local properties.

*2.  _apply_ includes an array as a parameter to pass values to the function. _call_ passes the values separated by commas, without an array. Otherwise they are identical. If your values are already in an array then use _apply_. If your values aren't already in an array then use _call_.

*3. _bind_ creates a new function, with an object in the function, and properties set in the object. You can then call the new function without referring to or going through the original function. The properties in the object in the original function can change without affecting the new function. Also you can run the new function on another object that was created as an instance of the original function, to make two instances of the function interact (with the bound properties persisting).

*4. _new_ indicates a _constructor_ to make objects. Constructors can make new objects that are instances of a prototype function, without two lines in the prototype function: 

    var object = {}
    ...
    return object;

Also you change _object.name = name_ to this.name = name_.

Also with a constructor you can put methods outside the prototype function by using _this_ to reference the prototype function.

#Bind
You are the restaurant manager at the http://en.wikipedia.org/wiki/Guardalavaca resort, on Cuba's most beautiful beach. A planeload of German tourists has arrived, and planeload of Korean tourists. You consult the new web app that the Cuban military has developed for resort management. (The _Fuerzas Armadas Revolucionarias_ run the tourism industry in Cuba.) The web app tells you to serve sauerkraut to the Germans and serve kim chee to the Koreans.

All goes well until you see a Korean man seated with the Germans. You signal for the tour guide to speak to you. She explains that Herr Kim's parents were Korean but he was born in Germany, speaks only German, and has never been to Korea. You query the web app as to whether Herr Kim should be served sauerkraut or kim chee, but the app returns _undefined_. You and the tour guide discreetly approach Herr Kim and ask his cabbage preference. "Bitte kim chee, danke!" he enthusiastically responds.

In hopes of furthering your career you contribute a new method to the code base. You find this code:

    var cabbagePreference = function(nationality) {
      if (nationality === "German") {return "Serve sauerkraut to Germans."};
      if (nationality === "Korean") {return "Serve kim chee to Koreans."};
    }

You want to write something like this:

    if (nationality === "Korean" && "anything else") {return "Serve kim chee."};

How do you write this line?