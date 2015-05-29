CSS declarations have three components:

	selector {
	  property: value;
	}

Together the three components are a _block_.

This blog post has three sections:

<ul>
	<li>Identifiers</li>
	<li>Combinators</li>
	<li>Specificity and Precedence</li>
</ul>

Selectors have two components: one or more identifiers of parts of the webpage, and, if your selector has more than one identifier, an operand connecting the identifiers.

<h2>Identifiers</h2>

There are several types of identifiers:

<ul>
	<li>* or Everything</li>
	<li>Elements</li>
	<li>Classes</li>
	<li>IDs</li>
	<li>Pseudo-Classes</li>
	<li>Pseudo-Elements</li>
	<li>Attributes</li>
</ul>

<h3>* or Everything</h3>

<code>*</code> selects everything in the document.

If you <em>really</em> want everything use these pseudo-elements

<code>*, *::before, *::after</code>

This selects everything and creates virtual first and last children of every element, i.e., it selects everything and creates more stuff to select that wasn't even there. 

This is sort like the Rolling Stones song <em>Some Girls</em>:

<blockquote>French girls they want Cartier<br>
Italian girls want cars<br>
American girls want everything in the world<br>
You can possibly imagine</blockquote>

Translated to CSS:

	.cartier {
	  desired-by: french-girls;
	}

	.cars {
	  desired-by: italian-girls;
	}

	*, *::before, *::after { 
	  desired-by: american-girls;
	}

<h3>Elements</h3>

Elements, also called tags, include &lt;p&gt;, &lt;p&gt;, &lt;div&gt;, etc. With HTML5 semantic elements such as &lt;main&gt;, &lt;nav&gt;, &lt;footer&gt;, etc. using elements as your selectors is straightforward and understandable, so should be your first choice. You just write the element with no special formatting.

<h3>Classes</h3>

Class selectors begin with a period:

	.class {
	  property: value;
	}

<h3>IDs</h3>

ID selectors begin with a hashtag or pound sign:

	#ID {
	  property: value;
	}

Using IDs as selectors is frowned upon as they make code less re-usable. Also, you might mistakenly use an ID twice, which isn't allowed.

<h3>Pseudo-Classes</h3>

Pseudo-classes specify a special state or relationship within a document. An element in the state of interaction is like a new class, e.g., a button that a mouse is hovering over should have a class like &lt;button class="hovering-mouse"&gt;. That syntax isn't possible so we have pseudo-classes instead.

Pseudo-class selectors begin with a colons:

	:pseudo-class {
	  property: value;
	}

The complete list of pseudo-classes is:

<strong>User Interaction</strong>
<code>:hover</code> <em>When the mouse hovers over an element</em>
<code>:focus</code> <em>An element that the user selected with the keyboard or activated with the mouse, typically a form input</em>
<code>:active</code> <em>When a mouse button is pressed, until the button is released</em>
<code>:link</code> <em>A link that has not yet been visited</em>
<code>:visited</code> <em>Selects links that have been visited</em>

<strong>Child and Siblings</strong>
<code>:first-child</code> <em>Any element that is the first child of its parent</em>
<code>:last-child</code> <em>Any element that is the last child of its parent</em>
<code>:nth-child(an+b)</code> <em>Specifies one or more children of a parent element; where a, n, and b are integers; n is required but a and b are optional; n specifies the selected child (e.g., :nth-child(3) selects the third child; a multiples n, e.g., :nth-child(2n) selects even children or 2, 4, 6, 8, etc., or use nth-child(even); b specifies where to start, e.g., :nth-child(2n+1) selects odd children, also you can use nth-child(odd); use -n+b to select the first children, e.g., nth-child(-n+3) selects the first three children.</em>
<code>:nth-last-child(an+b)</code> <em>Same as :nth-child but counts backwards</em>
<code>:only-child</code> <em>Selects any element that is the only child of its parent</em>

<code>:first-of-type</code> <em>Any element that is the first sibling in the list of children of its parent</em>
<code>:last-of-type</code> <em>Any element that is the last sibling in the list of children of its parent</em>
<code>:nth-of-type()</code> <em>Similar to :nth-child</em>
<code>:nth-last-of-type()</code> <em>Similar to :nth-last-child</em>
<code>:only-of-type</code> <em>Similar to :only-child</em>

<code>:empty</code> <em>An element with no children</em>

<strong>Form Inputs</strong>
<code>:checked</code> <em>Any radio, checkbox, or option element that is checked or toggled on</em>
<code>:in-range</code> <em>An element whose value attribute is in the specified range, e.g., a form input with an attribute allowing numbers from 1 to 10</em>
<code>:out-of-range</code> <em>An element whose value attribute is out of the specified range, e.g., a form input with an attribute allowing numbers from 1 to 10</em>
<code>:optional</code> <em>Optional form elements</em>
<code>:required</code> <em>Required form elements</em>
<code>:read-write</code> <em>Specifies elements that users can edit, e.g., text input elements</em>
<code>:read-only</code> <em>Specifies elements that users can't edit</em>
<code>:valid</code> <em>Any &lt;input&gt; or &lt;form&gt;whose content validates, e.g., a correct zip code</em>
<code>:invalid</code> <em>Any &lt;input&gt; or &lt;form&gt;whose content fails to validate, e.g., a zip code with letters</em>

<strong>Functional</strong>
<code>:not()</code> <em>E.g.,</em> 
&nbsp;&nbsp;<code>p:not(.classy) { color: red; }</code>
&nbsp;&nbsp;<code>body :not(p) { color: green; }</code>
Also use to increase specificity:
&nbsp;&nbsp;<code>foo</code>
&nbsp;&nbsp;<code>foo:not(bar)</code> <em>Same function but higher specificity</em>

<code>:default</code> <em>The default element in a group of similar elements</em>

<code>:enabled</code> <em>Any enabled element</em>
<code>:disabled</code> <em>Any disabled element</em>

<strong>JavaScript</strong>
<code>:indeterminate</code> <em>Any element whose indeterminate DOM property is set to true by JavaScript</em>

<strong>Languages</strong>
<code>:lang()</code> <em>Elements specified to be in the identified language</em>

<strong>HTML</strong>
<code>:root</code> Selects the &lt;html&gt; element but with higher specificity
<code>:target</code> <em>Selects elements with specified IDs</em>

<strong>Printing documents</strong>
<code>:first</code> <em>For printing documents (first page)</em>
<code>:left</code> <em>For printing documents (verso or left page)</em>
<code>:right</code> <em>For printing documents (recto or right page)</em>

<strong>Experimental</strong>
<code>:dir()</code> <em>Directionality</em>
<code>:fullscreen</code> <em>Any element being displayed full-screen</em>
<code>:scope</code> <em>For new selector reference points specified in HTML with &lt;style&gt;</em>

<h4>More About Child and Sibling Selectors</h4>
Was that clear or does we need more explanation?

<h3>Pseudo-Elements</h3>

Pseudo-elements select a special part of a document.

Pseudo-elements selectors begin with two colons:

	::pseudo-element {
	  property: value;
	}

However, CSS 2.1 used single colons for pseudo-elements, and CSS 3 changed to double-colons. All browsers will recognize pseudo-elements with either single or double colons, but only newer browsers recognize the double colons, so it may be better to use a single colon.

There are only six pseudo-elements:

<code>::before</code> <em>Creates a virtual first child of the selected element</em>
<code>::after</code> <em>Creates a virtual last child of the selected element</em>

<code>::first-letter</code> <em>Selects the first letter of the first line of a block, e.g., to make a first letter of a paragraph big</em>
<code>::first-line</code> <em>Selects the first line of a block, e.g., to remove indentation</em>
<code>::selection</code> <em>Selects a portion of a documents selected by the user, typically with the mouse</em>
<code>::backdrop</code> <em>Selects the layer below or behind the top layer</em>

<h4>::before and ::after</h4>

These pseudo-elements match a virtual first or last child of a selected element. I.e., they create another child either before or after the first or last child. They are usually paired with the <code>content</code> property:

	.exciting-text::after {
	  content: "<- now this *is* exciting!"; 
	  color: green;
	}

	.boring-text::after {
	  content:    "<- BORING!";
	  color:      red;
	}

<h3>Attributes</h3>

Attribute selectors are between brackets:

	[attribute] {
	  property: value;
	}

For example, to make the titles of images red:

	img[title] {
	  color: red;
	}

You can put grep characters into your attributes, e.g.,:

<code>a[href^="http://]</code>

finds href attributes which start with a web link.

To add an icon after external links, 

	a[href^="http://]::after {
	  content: ""/
	  background: "icon.gif";
	}

<code>content: ""</code> is usually used for icons.

<h2>Combinators</h2>

CSS selector combinators enable you to use two or more identifiers. 

w3.org and w3schools say that there are only four combinators:

	<em>space</em>
	>
	~
	+

However, I count eight:

	<em>space</em>
	<em>no space</em>
	>
	,
	~
	+
	&& and
	|| or

One <a href="https://learnboost.github.io/stylus/docs/operators.html">website</a> says there are about 30!

<h3>Descendant combinator</h3>

	article p {
	  property: value;
	}

The <em>descendant combinator</em> selects every &lt;p&gt; that is a child of &lt;article&gt;. This is inherited to grandchildren, great-grandchildren, etc.

Try not to nest selectors more than three deep. You can skip a middle selector, e.g., _article p_ might skip an _h1_ in between.

<h3>Child combinator</h3>

	article > p {
	  property: value;
	}

The <em>descendant combinator</em> selects every &lt;p&gt; that is a child of &ltarticle&gt;. This doesn't inherit to grandchildren, etc.

<h3>Chain combinator</h3>

	article.my-class {
	  property: value;
	}

The <em>chain combinator</em> selects every <code>class="my-class"</code> that is within an &lt;article&gt;. This is different from

	article .my-class {
	  property: value;
	}

which finds every <code>class="my-class"</code> that is a descendant of an &lt;article&gt;. 

<h3>General sibling combinator</h3>

	h2 ~ p {
	  property: value;
	}

The <em>general sibling combinator</em> selects every &lt;p&gt; that is a sibling of an &lt;h2&gt;. For example,

	<h2>Title</h2>
	<p>Paragraph example.</p>
	<p>Paragraph example.</p>
	<p>Paragraph example.</p>
	<div class="box">
	  <p>Paragraph example.</p>
	</div>

the style will be applied to the first three paragraphs but not the last paragraph.

<h3>Following sibling combinator</h3>

<code>h2 + p</code> {
&nbsp;&nbsp;property: value;
}

The proper (but misleading) name is <em>adjacent sibling combinator</em>.

The following sibling combinator finds elements that immediately follow another element, e.g., 

	<h2>Title</h2>
	<p>Paragraph example.</p>
	<p>Paragraph example.</p>
	<p>Paragraph example.</p>
	<div class="box">
	  <p>Paragraph example.</p>
	  <p>Paragraph example.</p>
	</div>

selects the second, third, and fifth paragraphs.

<h4>Pizza Menu Example</h4>

To make a website where customers can select thin crust or thick crust, with CSS-styled buttons instead of default HTML radio buttons, this CSS selector was used:

	fieldset .radio input[type='radio'] + label {
	  color: red;
	  /*border: medium dashed green;*/
	  background-color: blue;
	/*  height: 25px;
	  width: 25px;*/
	}

	fieldset .radio input[type='radio']:checked + label {
	  color: black;

	  background-color: pink;

	/*  height: 25px;
	  width: 25px;*/
	}

	label {
	  display: block;
	  height: 75px;
	  width: 100px;
	  background-color: pink;
	  border-radius: 5px;
	  border: thin solid black;
	  text-align: center;
	}

The HTML had a radio button element followed by a label element. The selector found the checked radio button, then styled the following sibling element ("label").

<h3>Group combinator</h3>

	h1, h2 + p {
	  text-indent: none;
	}

removes the indentation from the first paragraph after the headings.

<h3>And combinator</h3>

	h2 && p {
	  property: value;
	}

<h3>Or combinator</h3>

	h2 || p {
	  property: value;
	}

<h3>Triple Combinators</h3>

<code>span + div + div</code> finds the second sibling <code>div</code> after the <code>span</code>.

<h2>Specificity and Precedence</h2>

When two styles conflict, the style with higher <em>specificity</em> or <em>precedence</em> wins. If the two styles have equal specificity then the last one wins.

The <a href="http://specificity.keegan.st">Specificity Calculator website</a> illustrates this clearly: 

<a href="https://www.bootchkas.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-03-at-12.27.25-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-03-at-12.27.25-PM.png" alt="Screen Shot 2015-05-03 at 12.27.25 PM" width="707" height="644" class="aligncenter size-full wp-image-1889" /></a>

Each element and pseudo-element in your selector is worth one point.

Each class, attribute, and pseudo-class is worth ten points.

Each ID is worth one hundred points.

Each inline style is worth one thousand points.

The Specificity Calculator is actually not true. A style with eleven selected elements won't beat a style with one selected class. But for practical purposes it works, i.e., an inline style can't be changed by a style sheet, an ID can't be changed by a class, etc.

While setting higher specificity numbers might sound like good coding, the opposite is true. For code to be reusable it's best to style selecting elements and pseudo-elements as much as possible; select classes, attributes, and pseudo-classes only when necessary; avoid IDs; and never use inline-styles. The ideal might be to use pseudo-class selectors such as <code>:nth-of-type</code>. You get the reusability of an element with the higher specificity of a class.