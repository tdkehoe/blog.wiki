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

###Exercise: Is there another way to refactor the code to eliminate repeated code?

####Solution

```javascript
var makeSquare = function(canvasWidth, canvasHeight, position, x, y, width, height, fill) {
  d3.select("body")
  .append("svg")
  .attr("width", canvasWidth)
  .attr("height", canvasHeight)
  .style("position", position)
  .append("rect")
  .attr("x", x)
  .attr("y", y)
  .attr("width", width)
  .attr("height", height)
  .attr("fill", fill);
};

makeSquare(500, 50, "absolute", 0, 0, 30, 30, "purple");
makeSquare(500, 50, "absolute", 20, 5, 30, 30, "blue");
makeSquare(500, 50, "absolute", 40, 10, 30, 30, "green");
makeSquare(500, 50, "absolute", 60, 15, 30, 30, "yellow");
makeSquare(500, 50, "absolute", 80, 20, 30, 30, "red");
```

##Mixing HTML and SVG

Let's return to our bar chart.

app.js:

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
.style("background-color", function(d) {
  return "rgb(0, 0, " + (d * 10) + ")";
})
.text(function(d) {
  return d;
});
```

style.css:
```javascript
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

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/rgb_data_driven.png)

###Exercise: Remove the labels and put in mean markers

Make line SVGs indicating the average.

####Solution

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
.style("background-color", function(d) {
  return "rgb(0, 0, " + (d * 10) + ")";
});

d3.selectAll("div")
.data(dataset)
.append("svg")
.attr("width", 125)
.attr("height", 20)
.append("line")
.attr("x1", d3.mean(dataset) * 5)
.attr("y1", 0)
.attr("x2", d3.mean(dataset) * 5)
.attr("y2", 20)
.attr("stroke", "red")
.attr("stroke-width", 3);
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/mean_bars.png)

###Exercise: Put the labels back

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
.style("background-color", function(d) {
  return "rgb(0, 0, " + (d * 10) + ")";
})
.text(function(d) {
  return d;
});

d3.selectAll("div")
.data(dataset)
.append("svg")
.attr("width", 125)
.attr("height", 20)
.append("line")
.attr("x1", d3.mean(dataset) * 5)
.attr("y1", 0)
.attr("x2", d3.mean(dataset) * 5)
.attr("y2", 20)
.attr("stroke", "red")
.attr("stroke-width", 3);
```

![screenshot](https://github.com/tdkehoe/D3-my-book/blob/master/pictures/means_and_labels.png)

That didn't work! The SVG canvases went onto the next lines, below the numbers. In other words, the SVG canvas becomes the child of the text, not the child of the div.

Adding ```.attr("position", "absolute")``` to the SVG canvas doesn't help. I don't know any way to fix this problem. My guess is that _text()_ is not doing what I expect. Let's look at the [documentation](https://github.com/mbostock/d3/wiki/Selections#text): "setting the text content will replace any existing child elements." This seems to say that the div has been replaced by the text, so the SVG canvases become children of the text instead of the divs.

###Exercise: Move labels to left of bars

Let's move the labels to the left of the bars.




