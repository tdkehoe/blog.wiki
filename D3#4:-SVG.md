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

```javascript
[
  {
    "x": 0,
    "y": 0,
    "width": 30,
    "height": 30,
    "fill": "purple"
  },
  {
    "x": 20,
    "y": 5,
    "width": 30,
    "height": 30,
    "fill": "blue"
  },
  {
    "x": 40,
    "y": 10,
    "width": 30,
    "height": 30,
    "fill": "green"
  },
  {
    "x": 60,
    "y": 15,
    "width": 30,
    "height": 30,
    "fill": "yellow"
  },
  {
    "x": 80,
    "y": 20,
    "width": 30,
    "height": 30,
    "fill": "red"
  }
]
```

Now write JavaScript to access the data and make the squares:

```javascript
d3.json("squares.json", function(error, dataset) {
  if (error) {
    console.log(error);
  } else {
    console.log(dataset[0].x);
    d3.select("body")
    .data(dataset)
    .append("svg")
    .attr("width", 500)
    .attr("height", 50)
    .style("position", "absolute")
    .append("rect")
    .attr("x", dataset[0].x)
    .attr("y", dataset[0].y)
    .attr("width", dataset[0].width)
    .attr("height", dataset[0].height)
    .attr("fill", dataset[0].fill);

    d3.select("body")
    .data(dataset)
    .append("svg")
    .attr("width", 500)
    .attr("height", 50)
    .style("position", "absolute")
    .append("rect")
    .attr("x", dataset[1].x)
    .attr("y", dataset[1].y)
    .attr("width", dataset[1].width)
    .attr("height", dataset[1].height)
    .attr("fill", dataset[1].fill);

    d3.select("body")
    .data(dataset)
    .append("svg")
    .attr("width", 500)
    .attr("height", 50)
    .style("position", "absolute")
    .append("rect")
    .attr("x", dataset[2].x)
    .attr("y", dataset[2].y)
    .attr("width", dataset[2].width)
    .attr("height", dataset[2].height)
    .attr("fill", dataset[2].fill);

    d3.select("body")
    .data(dataset)
    .append("svg")
    .attr("width", 500)
    .attr("height", 50)
    .style("position", "absolute")
    .append("rect")
    .attr("x", dataset[3].x)
    .attr("y", dataset[3].y)
    .attr("width", dataset[3].width)
    .attr("height", dataset[3].height)
    .attr("fill", dataset[3].fill);

    d3.select("body")
    .data(dataset)
    .append("svg")
    .attr("width", 500)
    .attr("height", 50)
    .style("position", "absolute")
    .append("rect")
    .attr("x", dataset[4].x)
    .attr("y", dataset[4].y)
    .attr("width", dataset[4].width)
    .attr("height", dataset[4].height)
    .attr("fill", dataset[4].fill);
  }
});
```
