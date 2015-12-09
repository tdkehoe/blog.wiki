#The Basics: Make a Bar Chart


##Installing D3.js

Go to ```https://d3js.org``` and either download the library or use the script link.

Your HTML page must include

```html
<meta charset="utf-8">
```

or

```html
<script charset="utf-8" type="text/javascript" src="d3.js"></script>
```

or

```html
<script type="text/javascript" src="d3.min.js"></script>
```

The minified D3 library doesn't need the UTF-8 character set.

##Chaining

D3 is a _functional_ language. In contrast, JavaScript is usually a _procedural_ or _object-oriented_ language. In other words, D3 is more like SQL, where you describe the results you want, not the steps to get there.

D3 statements are usually chained using dot notation, for example:

```javascript
d3.select("body").append("p").text("Hello, world.");
```

or

```javascript
d3.select("body")
.append("p")
.text("Hello, world.");
```

This saves writing this:

```javascript
d3.select("body").style("color", "black");
d3.select("body").style("background-color", "white");
...
```

Instead you can write:

```javascript
d3.select("body")
.style("color", "black")
.style("background-color", "white")
...


More importantly, each statement in the chain takes an input and produces an output. The input is the statement's argument. The output is passed to the next statement in the chain. This is straightforward if the same value is passed on. But some statements pass on an output different from the input, in which case you may want to break the chain and save the output as a variable.

Start D3 chains with ```d3```:

```javascript
d3
```

Next, most D3 chains _select_ a DOM element:

```javascript
.select("body")
```

The input (argument) is a DOM element, in quotation marks (single or double?). The output of ```.select()``` is the first element of the DOM that matches the input. ```.selectAll()``` selects all of the matching elements.

Next, most D3 chains create or _append_ a new DOM element

```javascript
.append("p")
```

Again, the DOM element is in quotation marks. The new DOM element is placed or appended within and at the end of the selected DOM element. You don't have to put in the angle brackets or closing tag, D3 knows that '''p''' is actually '''<p></p>```.

 ```javascript
.text("Hello, world.")
```

```text()``` takes a string and inserts it between the opening and closing tags of the
current selection. Again, the argument must be in quotations. (What happens when you put a method in, without quotes?) This chain will insert ```<p>Hello, world.</p>```.

```javascript
;
```

All D3 statements must end with ```;```.

##File Structure
Make an ```index.html``` file:

```javascript
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <link rel="stylesheet" href="style.css">
  <title>My So-Called D3 Project</title>
</head>
<body>
  
  <script type="text/javascript" src="d3.min.js"></script>
  <script type="text/javascript" src="app.js"></script>
</body>
</html>
```

Make a ```style.css``` file.

Make a ```app.js``` file and put the D3 chain in it:

```javascript
d3.select("body")
.append("p")
.text("Hello, world.");
```

Your file structure should look like this:

```
├── app.js
├── d3.min.js
├── index.html
└── style.css
```

##Spin Up a Server

In the terminal, go to your project folder and enter:

```
http-server -c-1 -o  
```

A browser window should open showing this:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/hello_world.png)


##Data

D3 can work with various formats of data files: arrays, comma-separated values (CSV), JSON objects, etc. We'll load a data array now, and look at other formats later.

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];
```

##Exercise: Console log your data.

Load this array and view it in the browser console. To use the console, in the Chrome browser type ```option-command-j```.

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/data_array.png)

Solution:

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

console.log(dataset);
```

##Binding Data

In the D3 chain, put ```.data(dataset)``` after ```.select()```. This _binds_ your data to the selected DOM elements. 


```javascript
d3.select("body")
.data(dataset)
...
```

_data()_ only binds arrays of data.

##Displaying Data

Instead of viewing data in the console, let's display the data on the webpage. We'll change ```.text("Hello, world.")``` to the dataset:


```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body")
.data(dataset)
.append("p")
.text(dataset);
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/text(dataset).png)


###Exercise: Breaking Stuff with _select()_ and _selectAll()

Try binding the data before selecting a DOM element:


```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.data(dataset)
.select("body")
.append("p")
.text(dataset);
```

That doesn't work! This seems backwards, as we usually start with data and then make the visual stuff. D3, in contrast, starts with the DOM elements and then binds the data elements to the DOM elements. You can read more about this at _Data Visualization with D3.js Cookbook_, by Nick Qi Zhu, pages 40-42. For now, just say _data binding_ instead of _data loading_. In D3 data has to be bound to DOM elements. Data doesn't float around free in D3 somewhere. It may seem like that, if we have an HTML document with no elements in the body, but we're binding the data to the body.

How about displaying each data element in its own paragraph?  We can make a function that return the data elements. We'll call the data elements _d_:


```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body")
.data(dataset)
.append("p")
.text(function(d) {
  return d;
});
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/just_5.png)

Hmm, that only displayed the first data element. We tried to bind five date elements to one DOM element. Each data element needs to have a corresponding DOM element. One DOM element can only display one data element.

How about changing ```select("body")``` to ```selectAll("p")```:

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.selectAll("p")
.data(dataset)
.append("p")
.text(function(d) {
  return d;
});
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/display_nothing.png)

That didn't work because there are no paragraphs to select. Nothing is displayed. We need to use a new statement: ```.enter()```. This statement compares the number of selected DOM elements to the number of data elements. If there aren't sufficient DOM elements it passes this information down to ```append()``` to make new paragraphs and place them in the DOM.

A third statement goes with _enter()_ and _append()_. _exit() again compared the number of selected DOM elements to the number of data elements, and removes any DOM elements that aren't bound to data elements. This is useful if data is changing. Our data isn't changing so we don't need _exit()_.

Because _enter()_ and _append()_ go together let's put them on the same line.

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.selectAll("p")
.data(dataset)
.enter().append("p")
.text(function(d) {
  return d;
});
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/enter.png)


That worked, sort of. When you inspect the elements in Chrome Dev Tools, you see that the ```<p>``` elements were added after the ```</body>```. Chrome can handle this mistake but it's bad HTML. Let's select both the body and the paragraphs:


```javascript```
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body").selectAll("p")
.data(dataset)
.enter().append("p")
.text(function(d) { 
  return d; 
});
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/select_body.png)

Why did we have to _select()_ the body and _selectAll()_ the paragraphs (which don't exist yet)? Let's try using ```select("body")``` and ```enter()```:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/select_body_enter.png)

That's strange! We bound the data to the body, then _enter()_ compared the number of selected DOM elements (one) to the number of data elements (five), and decided that four more DOM elements needed to be created. We stated ```append("p")``` to create four new paragraphs. The four new paragraphs were appended after the body. We had five DOM elements (the body and four paragraphs) but my guess is that the problem was the elements were different types. It looks like D3 can either bind the 5 to the body or bind the following four data elements to the four paragraphs, but not both.

When we use both ```select("body")``` and ```selectAll("p")``` we're first selecting the body as where we want our stuff. Then we're selecting paragraph as the type of element we want to bind the data to. We bind the data, then _enter()_ checks how many paragraphs need to be made, then _append()_ creates the necessary DOM elements. Finally the _text()_ function displays the data.

Note that in JavaScript you generally work with one DOM element at a time:

```javascript
var div = document.createElement("div");
div.innerHTML = "Hello, world!";
document.body.appendChild(div);
```

In D3 (and jQuery) you generally work with groups of DOM elements, bound to sets (arrays) of data. If you find yourself trying to select a single DOM element and a single data element, you're probably doing something wrong. In other words, D3 is sort of like a _forEach_ loop that iterates through arrays.


###Exercise: I can count up to 25

Make this:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/i_can_count_up_to_25.png)

####Solution:

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body").selectAll("p")
.data(dataset)
.enter().append("p")
.text(function(d) {
  return "I can count up to " + d;
});
```

##Styling Elements

Let's add ```.style("color", "red")``` to the chain to make the data red:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/red.png)

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body").selectAll("p")
.data(dataset)
.enter().append("p")
.text(function(d) {
  return "I can count up to " + d;
})
.style("color", "red");;
```

###Exercise: Alternate red and black paragraphs

Make this:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/alternate_black_and_red.png)

####Solution:

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body").selectAll("p")
.data(dataset)
.enter().append("p")
.text(function(d) {
  return "I can count up to " + d;
})
.style("color", function(d) {
  if (d % 2 == 0) { // if datum is an even number
    return "red";
  } else { // if datum is an odd number
    return "black";
  }
});
```

##Make a Column Chart

In ```style.css``` add these styles:

```css
div.bar {
  display: inline-block;
  width: 20px;
  height: 75px; /* We'll override height later */
  background-color: teal;
}
```

If you were to put a ```<div class="bar"></div>``` in your HTML file you'd see this (you don't have to do this):

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/rectangle.png)

Let's hook up this CSS style to our D3 chain using ```.attr("class", "bar")``. Also change ```"p"``` to ```"div"``` on lines three and six:

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body").selectAll("div")
.data(dataset)
.enter().append("div")
.attr("class", "bar");
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/teal_box.png)

The five data elements produced five rectangles, next to each other.

Let's override the 75px height in the CSS file with this function:

```javascript
.style("height", function(d) {
  return d + "px";
});
```

You should see:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/small_stairs.png)

###Exercise: Make Columns Taller

Make the columns taller, and add a few pixels between the columns:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/siggraph.png)

####Solution:

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body").selectAll("div")
.data(dataset)
.enter().append("div")
.attr("class", "bar")
.style("height", function(d) {
  var barHeight = d * 5; //Scale up by factor of 5
  return barHeight + "px";
});
```

Also in the CSS file add some space between the bars. You can remove the height.


```css
div.bar {
  display: inline-block;
  width: 20px;
  background-color: teal;
  margin-right: 2px;
}
```

###Exercise: Make a Bar Chart

Make this:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/bar_chart.png)

####Solution:

In ```app.js``` change _height_ to _width_:

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body").selectAll("div")
.data(dataset)
.enter().append("div")
.attr("class", "bar")
.style("width", function(d) {
  var barWidth = d * 5; //Scale up by factor of 5
  return barWidth + "px";
});
```

In the ```style.css``` change _width_ to _height_, _inline-block_ to _block_, and _margin-right_ to _margin_bottom_:

```css
div.bar {
  display: block;
  height: 20px;
  background-color: teal;
  margin-bottom: 2px;
}
```

##Labels

We can combine the data text and the bar chart by adding ```.text(function(d) {return d;});``` to the chain:

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

d3.select("body").selectAll("div")
.data(dataset)
.enter().append("div")
.attr("class", "bar")
.style("width", function(d) {
  var barWidth = d * 5; //Scale up by factor of 5
  return barWidth + "px";
})
.text(function(d) {
  return d;
});
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/bar_chart_labels.png)

###Exercise: White labels, on right

Change ```style.css``` to make the labels white, on the right, with a little padding:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/labels_white.png)

####Solution:

```css
div.bar {
  display: block;
  height: 20px;
  background-color: teal;
  margin-bottom: 2px;
  color: white;
  text-align: right;
  padding-right: 3px;
  box-sizing: border-box;
}
```

##Background Color Changes With Data Values

You can override the teal background color with a data-driven color by adding 

```javascript
.style("background-color", function(d) {
  return "rgb(0, 0, " + (d * 10) + ")";
});
```

The first parameter is the red value (0), the second parameter is the green value (0), and the third parameter is the blue value, which is the value of the data times ten.

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/rgb_data_driven.png)


#Scales

"Spend enough time with D3, and you start to realize that scales are everything. Get your scales right and everything is easier. Misplace a number or get a calculation wrong and your charts fall apart." -- Chris Amico (http://eyeseast.github.io/visible-data/2013/08/28/responsive-charts-with-d3/)

The line ```var barWidth = d * 5;``` uses 5 as a _magic number_ to make the bar widths look right in the container (e.g., the browser window). It'd be better to calculate this number instead of hard-coding it. This is a _scale_. The two values of a scale are the _domain_ and the _range_. _Domain_ is our data's largest value. _Range_ is the width of the container. Let's assume for now that the range is known and fixed, i.e., we're not doing responsive design for devices ranging from 4" phones to 27" monitors. 

Let's make our container (and range) 420 pixels wide: ```.range([0, 420])```.

The domain is calculated from the data: ```.domain([0, d3.max(data)])```.

We'll make a variable ```scaleX``` for the horizontal scale:

```javascript
var scaleX = d3.scale.linear()
    .domain([0, d3.max(data)])
    .range([0, 420]);
```

Putting it together:

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

var scaleX = d3.scale.linear()
    .domain([0, d3.max(dataset)])
    .range([0, 420]);

console.log(scaleX);

d3.select("body").selectAll("div")
.data(dataset)
.enter().append("div")
.attr("class", "bar")
.style("width", function(d) {
  var barWidth = scaleX(d);
  return barWidth + "px";
})
.text(function(d) {
  return d;
});
```

Note that _scaleX_ isn't a number so we can't write ```d * scaleX```. The console log shows that it's a function so we write ```scaleX(d)```.

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/scale420.png)


#Other Data Formats

_data()_ only accepts arrays. However, D3 has various methods to read other file types and formats and reformat them into arrays.

If you set the range of the scale, the range must be calculated in the callback function, after the data loads:

```javascript
d3.json("data.json", type, function(error, data) {
  x.domain([0, d3.max(data, function(d) { return d.value; })]);
...
```

##CSV, TSV, and DSV Files

Here is a sample CSV file, saved as ```food.csv```:

```
Food,Deliciousness
Apples,9
Green Beans,5
Egg Salad Sandwich,4
Cookies,10
Vegemite,0.2
Burrito,7
```

The top line consists of the column titles or _keys_. The following lines are the _values_.

To load this file:

```javascript
d3.csv("food.csv", function(data) {
  console.log(data);
});
```

```csv()``` takes two arguments: the filename (with its path), and a callback function. The callback function exceutes after the data loads. The callback function's parameter is the data that was loaded.

The csv file is converted into an array of objects. Only six objects were created, despite the file having seven lines. The first line becomes the keys of the objects. There are two elements in the first line ("Food," "Deliciousness") so each object has two key-value pairs (_properties_). The following six lines then provide the values for the properties.

```csv()``` stores all keys and values as strings.

For tab-separated values use ```tsv()```.

```dsv()``` allows you to specify the delimiter. For example, you could specify semi-colons delimiting data.

##Error Handling

The callback function can take two arguments: _error_ and _data_:

```javascript
d3.csv("food.csv", function(error, data) {
  if (error) {
    console.log(error);
  } else {
    console.log(data);
  }
});
```


##JSON Files or Objects

To load JSON files or objects:

```javascript
d3.json("waterfallVelocities.json", function(json) {
  console.log(json);
});
```

###Exercise: View CSV Data

Load the CSV file ```food.csv``` and view it in the browser console:

```
Food,Deliciousness
Apples,9
Green Beans,5
Egg Salad Sandwich,4
Cookies,10
Vegemite,0.2
Burrito,7
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/data_csv.png)

####Solution:

Make a file ```food.csv```:

```
├── README.md
├── app.js
├── d3.min.js
├── food.csv
├── index.html
├── style.css
```

```javascript
d3.csv("food.csv", function(data) {
  console.log(data);
});
```

###Exercise: Load a CSV file and get an error message:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/error_csv.png)

####Solution:

Rename the file ```food.csv``` to ```notfood.csv```.


##Binding JSON Objects, er, Arrays

I thought that JSON objects were enclosed in curly brackets. D3 can only read JSON objects enclosed in square brackets. Here is an example of what D3 thinks is a JSON object:

```json
[
  {
    "Food": "Apples",
    "Deliciousness": 9
  },
  {
    "Food": "Green Beans",
    "Deliciousness": 5
  },
  {
    "Food": "Egg Salad Sandwich",
    "Deliciousness": 4
  },
  {
    "Food": "Cookies",
    "Deliciousness": 10
  },
  {
    "Food": "Vegemite",
    "Deliciousness": 0.2
  },
  {
    "Food": "Burrito",
    "Deliciousness": 7
  }
]
```

###Exercise: Display one element from a JSON object

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/apples.png)

####Solution:

Put the JSON object in a file called ```food.json```.

```javascript
d3.json("food.json", function(error, dataset) {
  if (error) {
    console.log(error);
  } else {
    console.log(dataset);
    d3.select("body")
    .data(dataset)
    .append("p")
    .text(dataset[0].Food);
  }
});
```

Note that we have two D3 statements. The first statement ```d3.json()``` loads the data. When the data is loaded the callback function executes. The second D3 statement is in the callback function. We don't want D3 to make a chart before the data loads.

###Exercise: Display all the foods from the JSON file

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/foods.png)

####Solution

```javascript
d3.json("food.json", function(error, dataset) {
  if (error) {
    console.log(error);
  } else {
    console.log(dataset);
    d3.select("body").selectAll("p")
    .data(dataset)
    .enter().append("p")
    .text(function(d) {
      return d.Food;
    });
  }
});
```

###Exercise: Display all data from a JSON file

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/apples9.png)

####Solution

```
d3.json("food.json", function(error, dataset) {
  if (error) {
    console.log(error);
  } else {
    console.log(dataset);
    d3.select("body").selectAll("p")
    .data(dataset)
    .enter().append("p")
    .text(function(d) {
      return (d.Food + ", " + d.Deliciousness);
    });
  }
});
```

#Consuming APIs

Some APIs return JSON objects with curly brackets, some with square brackets. D3 can only read JSON objects with square brackets.

##APIs With Curly Brackets
To load an API that returns a JSON object with curly brackets, push your JSON object into an array:

```javascript
d3.json("http://soda.demo.socrata.com/resource/earthquakes.json?$where=magnitude > 5.5", function(error, dataset) {
  if (error) {
    console.log(error);
  } else {
    console.log(dataset);
    var dataArray = [];
    dataArray.push(dataset);
    console.log(dataArray);
    d3.select("body").selectAll("p")
    .data(dataArray)
    .enter().append("p")
    .text(function(d) {
      return (d.success);
    });
  }
});
```

###Exercise: Make a bar chart of earthquake magnitudes

Use this API:

```
http://soda.demo.socrata.com/resource/earthquakes.json?$where=magnitude > 5.5
```

to make this:

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/earthquake_barchart.png)

####Solution

Start by loading the API and binding _magnitude_ to the DOM:

```javascript
d3.json("http://soda.demo.socrata.com/resource/earthquakes.json?$where=magnitude > 5.5", function(error, dataset) {
  if (error) {
    console.log(error);
  } else {
    console.log(dataset);
    d3.select("body").selectAll("p")
    .data(dataset)
    .enter().append("p")
    .text(function(d) {
      return (d.magnitude);
    });
  }
});
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/earthquake_magnitude_numbers.png)

Now add in the styling:

```javascript
d3.json("http://soda.demo.socrata.com/resource/earthquakes.json?$where=magnitude > 5.5", function(error, dataset) {
  if (error) {
    console.log(error);
  } else {
    console.log(dataset);
    d3.select("body").selectAll("p")
    .data(dataset)
    .enter().append("div")
    .attr("class", "bar")
    .style("width", function(d) {
      var barWidth = (d.magnitude -5) * 500;
      return barWidth + "px";
    })
    .text(function(d) {
      return d.region;
    })
  }
});
```


##Binding Functions as Data

See _Data Visualization with D3.js Cookbook_, by Nick Qi Zhu, pages 51-54.

#Additional Topics

##SVG

Scalable Vector Graphics (SVG) is a vector image format with support for interactivity and animation. SVG graphics have more capabilities than the HTML/CSS graphics we used for the bar charts.

The official documentation for SVG is at (https://developer.mozilla.org/en-US/docs/Web/SVG)[https://developer.mozilla.org/en-US/docs/Web/SVG]. A tutorial is at (https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial)[https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial].

In your _index.html_ file, add this line:

```html
<svg width="50" height="50">
  <circle cx="25" cy="25" r="22" fill="blue" stroke="gray" stroke-width="2"/>
</svg>
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/blue_circle.png)

The element ```<svg width="50" height="50"></svg>``` creates a canvas for the SVG image. If you'll inspect the elements you'll see this highlighted. SVG images are placed in this canvas, relative to the upper left corner of the canvas.

The element ```<circle cx="25" cy="25" r="22" fill="blue" stroke="gray" stroke-width="2"/>``` creates a circle whose center is 25 pixels right and 25 pixels down from the upper left corner of the canvas, and a radius of 22 pixels. The fill color is blue. The stroke color is gray and 2 pixels wide.

Now we'll move this circle to the D3 file:

```javascript
d3.select("body")
.append("svg")
.attr("width", 50)
.attr("height", 50)
.append("circle")
.attr("cx", 25)
.attr("cy", 25)
.attr("r", 22)
.style("fill", "blue")
.style("stroke", "gray")
.style("stroke-width", "2");
```

###Exercise: Bar chart with mean

Make this bar chart. The red lines indicate the mean. (The average of 5 + 10 + 15 + 20 + 25 = 15.)

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/bar_graph_with_mean.png)

####Solution

```javascript
var dataset = [ 5, 10, 15, 20, 25 ];

var scaleX = d3.scale.linear()
    .domain([0, d3.max(dataset)])
    .range([0, 420]);

console.log(scaleX);

d3.select("body").selectAll("div")
.data(dataset)
.enter().append("div")
.attr("class", "bar")
.style("width", function(d) {
  var barWidth = scaleX(d);
  return barWidth + "px";
})
.append("svg")
.attr("width", 420)
.attr("height", 20)
.append("line")
.attr("x1", scaleX(d3.mean(dataset)))
.attr("y1", 0)
.attr("x2", scaleX(d3.mean(dataset)))
.attr("y2", 20)
.style("stroke", "red")
.style("stroke-width", "3");
```

We append the SVG element to each div. We could hardcode ```.attr("x1", 15``` but instead we can let D3 calculate the mean with ```d3.mean(dataset)```, then scale it with ```scaleX(d3.mean(dataset))```.

##Layering SVGs

SVGs can be layered:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Layered Squares</title>
</head>
<body>

  <svg width="500" height="50">
    <rect x="0" y="0" width="30" height="30" fill="purple"/>
    <rect x="20" y="5" width="30" height="30" fill="blue"/>
    <rect x="40" y="10" width="30" height="30" fill="green"/>
    <rect x="60" y="15" width="30" height="30" fill="yellow"/>
    <rect x="80" y="20" width="30" height="30" fill="red"/>
  </svg>

</body>
</html>
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/layered_squares.png)

Let's try to do the same thing in D3.

```javascript
d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 0)
.attr("y", 0)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "purple");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 20)
.attr("y", 5)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "blue");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 40)
.attr("y", 10)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "green");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 60)
.attr("y", 15)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "yellow");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 80)
.attr("y", 20)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "red");
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/svg_squares.png)

Let's try this another way:

```javascript
d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)

.append("rect")
.attr("x", 0)
.attr("y", 0)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "purple")

.append("rect")
.attr("x", 20)
.attr("y", 5)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "blue")

.append("rect")
.attr("x", 40)
.attr("y", 10)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "green")

.append("rect")
.attr("x", 60)
.attr("y", 15)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "yellow")

.append("rect")
.attr("x", 80)
.attr("y", 20)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "red");
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/purple_square.png)

That's worse! Let's try something else:

```javascript
d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 0)
.attr("y", 0)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "purple")

.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 20)
.attr("y", 5)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "blue")

.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 40)
.attr("y", 10)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "green")

.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 60)
.attr("y", 15)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "yellow")

.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 80)
.attr("y", 20)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "red");
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/another_purple_square.png)

That's no different. Let's trying CSS _position: absolute_:

```javascript
d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 0)
.attr("y", 0)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "purple")
.style("position", "absolute");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 20)
.attr("y", 5)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "blue")
.style("position", "absolute");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 40)
.attr("y", 10)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "green")
.style("position", "absolute");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 60)
.attr("y", 15)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "yellow")
.style("position", "absolute");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.append("rect")
.attr("x", 80)
.attr("y", 20)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "red")
.style("position", "absolute");
```

No difference. Inspecting the elements, note that _position: absolute_ is in the rectangles, not in the SVGs. Let's try something:

```javascript
d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.style("position", "absolute")
.append("rect")
.attr("x", 0)
.attr("y", 0)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "purple");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.style("position", "absolute")
.append("rect")
.attr("x", 20)
.attr("y", 5)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "blue");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.style("position", "absolute")
.append("rect")
.attr("x", 40)
.attr("y", 10)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "green");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.style("position", "absolute")
.append("rect")
.attr("x", 60)
.attr("y", 15)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "yellow");

d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.style("position", "absolute")
.append("rect")
.attr("x", 80)
.attr("y", 20)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "red");
```

Success!

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/absolute_svgs.png)

The lesson is to CSS position the SVG _canvas_, not the SVG _element_. The element is positioned in the canvas, and the canvas is positioned with CSS.

Let's remove the repeated code:

```javascript
d3.select("body")
.append("svg")
.attr("width", 500)
.attr("height", 50)
.style("position", "absolute")

.append("rect")
.attr("x", 0)
.attr("y", 0)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "purple")

.append("rect")
.attr("x", 20)
.attr("y", 5)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "blue")

.append("rect")
.attr("x", 40)
.attr("y", 10)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "green")

.append("rect")
.attr("x", 60)
.attr("y", 15)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "yellow")

.append("rect")
.attr("x", 80)
.attr("y", 20)
.attr("width", 30)
.attr("height", 30)
.attr("fill", "red");
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/svg_child_elements.png)

Whoops, that broke it. The lesson is that each SVG element must have its own canvas. You can't append multiple SVG elements to a single SVG canvas.

Let's try reducing the repeated code by putting the values into a JSON object.




##Advanced Selection

In addition to _select()_ and _selectAll()_, you may want to do advanced data selection:

###Iterating through a selection

You may want to iterate through each element within a selection and modify each element differently according to position.

###Performing subselection

You may need to perform scoped selection when working on visualization. For example, you may want to select all div elements within a particular section element.

Learn more at:

_Data Visualization with D3.js Cookbook_, by Nick Qi Zhu, pages 23-38.

##More Types of Charts

###Line Chart

###Area Chart

###Scatter Plot Chart

###Bubble Chart

###Bar Chart

##Pie Chart

##Stacked Area Chart

##Treemap

##Tree

##Enclosure Diagram

#Filtering Data With _filter()_