In addition to <code>for</code> loops, JavaScript also has <code>for in</code>, <code>for of</code>, and <code>forEach</code> loops.

#<code>for</code> loops

<code>for</code> loops have three optional expressions, which are similar to arguments in a function:
* _initialization_ is typically <code>var i = 0</code> 
* _condition_ tells the loop when to end , e.g., <code>i < 9</code>
* _final-expression_ tells the loop what to do at the end of each loop iteration, typically <code>i++</code>

<code>for</code> loops also have a _statement_ inside curly brackets, e.g.,

<pre><code>
for (var i = 0; i <9; i++) {
   console.log(i);
}
</code></pre>

#<code>for...in</code> loops

<code>for...in</code> and <code>for...of</code> iterate over objects (not arrays).
* <code>for...in</code> iterates over the keys of the properties in the object. It was in the original JavaScript.
* <code>for...of</code> iterates over the values of the properties in the object. <code>for...of</code> was new in ES2015.

It's best to use <code>let</code> instead of <code>var</code> in <code>for...in</code> loops.

<code>forEach()</code> iterates over arrays. It was new in ES5.1.







<pre><code>
var posts = [a:"Best Nut Recipes", b:"Click-Baiting for Small-Brain Bass", c:"Escalator Running"];

for (let post in posts) {
   console.log(post);
}
</code></pre>