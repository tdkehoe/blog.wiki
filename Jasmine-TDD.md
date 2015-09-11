#Directory structure and initialization

In the project root directory, run

```
jasmine init
```

This creates two directories and a file:

```
spec/support/jasmine.json
```

Next, create two files:

```
touch spec/spec.js
touch app.js
```

The directory should now look like:

```
spec/support/jasmine.json
spec/spec.js
app.js
```

#app.js
_app.js_ is an object of keys and methods. The name of the object is _module.exports_.

```
module.exports = {
  nameOfTest: function() {
    console.log("Connected!");
    // code goes here;
    return anyName;
  },
  anotherTest: function() {
    // more code;
    // return somethingElse;
  }
};
```

The line _console.log("Connected!");_ will indicate whether _spec.js_ and _app.js_ are hooked up.

#spec.js
In _spec.js_:

```
var app = require('./../app.js');

var inputData = ['red', 'green', 'blue'];

describe('Test nameOfTest', function() {
  it('Description of code', function() {
    expect(app.nameOfTest(inputData))
    .toEqual(outputData);
  });
});

var moreInputData = [...]

describe('Test anotherTest', function() {
  xit('Description of code', function() {
    expect(app.nameOfOtherTest(moreInputData))
    .toEqual(outputData);
  });
});
```

You can write the test on one line:

```
    expect(app.nameOfTest(inputData)).toEqual(outputData);
```

However, the nested parentheses can be confusing! Breaking this into two lines makes the parentheses more clear. If you get the error message "undefined is not a function" on this line, then you may have a parentheses nesting problem.

_xit_ comments out the test. Remove the x to run the test.

#Run jasmine
Run the tests from the root directory with the command

```
jasmine
```