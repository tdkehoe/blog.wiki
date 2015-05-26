When we think of CSS, we usually think about colors, fonts, etc. But there's another side to CSS: positioning. An Amazon search found no books about CSS positioning. Most books about CSS mix stuff like drop shadows and rounded corners with positioning. This post is purely about positioning.

<h2>Box Model Layout</h2>

The Domain Object Model (DOM) models a webpage as parent elements and descendant elements, or elements within elements. Each element translates into <em>rendering boxes</em> on the webpage. So a webpage displays boxes within boxes.
                                                          

	<body>

	  <header>
		<nav>
		  <ul>
			<li>Home</li>
			<li>Contact Us</li>
		  </ul>
		</nav>
	  </header>

	  <main>
		<article>
		  <p>Lorem ipsum</p>
		</article>
		</main>

	</body>


The body is the largest box, i.e., the browser window. The header is another box, the navigation bar is a box within the header, and the Home and Contact Us buttons are box in the navigation bar.

Main is another box, each article is a box inside main, and each paragraph is a box within its parent article.

When designing a webpage, first draw the boxes.

<h3>Box-Sizing</h3>

Next, draw the <em>content</em>, <em>padding</em>, <em>border</em>, and <em>margin</em> boxes.

<a href="https://www.bootchkas.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-01-at-8.14.29-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-01-at-8.14.29-PM.png" alt="Screen Shot 2015-05-01 at 8.14.29 PM" width="512" height="319" class="aligncenter size-full wp-image-1821" /></a>

<em>Content</em> is text, images, etc. These are often inside a <em>border</em>. The padding sets the space between the content and the border. The <em>margin</em> sets the space between the borders of boxes.

By default browsers determine the height and width of elements by the content size. But for many web designs it makes more sense to specify the height and width of the boxes' borders. For example, on a navigation bar you want all the buttons to be the same size, with content like "Home" and "Contact Us" taking about more or less space in each button. Thus in the CSS style sheet you can set:

	nav {

	  box-sizing: border-box;

	}

The three options for box-sizing are:

	box-sizing: content-box;

	box-sizing: border-box;

	box-sizing: padding-box;

On a Navigation bar, you usually don't have padding between the buttons, so <code>box-sizing: padding-box;</code> doesn't make sense. But if your boxes have padding between them, then <code>box-sizing: padding-box;</code> makes sense. <code>box-sizing: content-box;</code> only makes sense if you're not using padding, borders, or margins. <code>box-sizing: content-box;</code> is the default, or what you get if you don't specify <code>box-sizing</code>.

<h3>Size Units</h3>

Box height and width can be set with either <em>pixels</em> or <em>percentages</em>. The other options are <em>em</em> and <em>rem</em>. Pixels are straightforward to understand but percentages are a better choice, at least for widths, especially with responsive web design (websites that resize to fit small or large screens).

<h3>Avoid Specifying Height</h3>

Webpage width is finite but height is unlimited. Specify the width of boxes but try to avoid specifying box height. This should avoid much box conflict.

<h3>Specifying Padding, Border, and Margin Sizes</h3>

	padding-top: 1px;
	padding-right: 2px;
	padding-bottom: 3px;
	padding-left: 4px;
	padding: 1px 2px 3px 4px;

The combined values are top, right, bottom, left. The mnemonic is TRouBLe.

<h3>Maximum and Minimum Height and Width</h3>

You may be able to avoid more headaches by using maximum or minimum heights and widths:

	max-width: 50%;
	min-width: 50%;
	max-height: 50%;
	min-height: 50%;

<h3>Overflow Control</h3>

If your content overflows your box, you can specify how the overflow is handled:

<code>overflow: visible;</code> <em>default</em>

<code>overflow: scroll;</code> <em>scroll bar</em>

<code>overflow: auto;</code> <em>adds scroll bars only when needed</em>

<code>overflow: hidden;</code> <em>your overflow content vanishes, which is bad, but this can make useful tricks with float-based layouts</em>

<h2>Display: Inline, Block, and Inline-Blocks</h2>

CSS has two types of boxes: <em>inline</em> and <em>block</em>. Inline elements include most text formatting, such as <code>&lt;strong&gt;</code> and <code>&lt;em&gt;</code>. Also <code>&lt;span&gt;</code> and <code>&ltam&gt;</code> are inline. These boxes line up one after the other on a line, like ducklings. They don't break onto the next line. You can add space to increase width but you can't add space to increase height. Inline elements are as wide as their content.

Block elements break the line. Examples include <code>&lt;h1&gt;</code>,<code>&lt;p&gt;</code>, <code>&lt;div&gt;</code>, and <code>&lt;li&gt;</code>. You can add space for height and width. Blocks stack on top of (actually, below) each other, unless you do some CSS magic. Block elements are as wide as their containers, and they are as tall as their descendants in the normal document flow.

Images have attributes of both inline and block. Images don't break the line, but you can specify the height.

The CSS parameter display: enables you to set whether an element is inline or block. For example, to make a horizontal navigation bar you may want to use <code>&lt;ul&gt;</code> and <code>&lt;li&gt;</code>. You can set

	li {
	&nbsp;&nbsp;display: inline;
	}

and the list items will line up one after the other horizontally.

	display: inherit
	display: initial
	display: unset

<h3>Display: none</h3>

<code>display: none;</code> removes an element from the webpage and doesn't leave an empty space. In contrast you leave an empty space with <code>opacity: 0</code> (and bring it back with <code>opacity: 1</code>). Another option is 

    visibility: visible;
    visibility: hidden;
    visibility: collapse;

    visibility: inherit;

Visibility switches off visible text but leaves instructions for screen readers for blind users.

<h3>Display: inline-block</h3>

<code>display: inline-block;</code> generates an element box with height as well as width that lines up like ducklings. This would be a better choice for a horizontal navigation bar than <code>display: inline;</code>

<h3>Display: flex</h3>

<code>display: flex;
display: inline-flex;</code>

These options are used for the flexbox model.

<h3>Display: inherit</h3>

	display: inherit
	display: initial
	display: unset

I don't know what these do.

<h2>Positioning</h2>

	position: static;
	position: relative;
	position: absolute;
	position: fixed;
	position: sticky;

	position: inherit;

<code>static</code> is the default or normal positioning.

<code>relative</code> is relative to itself, i.e., to the element's status position.

<code>absolute</code> is positioned relative to its closest explicitly positioned ancestor. If no ancestor is positioned, then the element is positioned relative to <code>&lt;body&gt;</code> (the upper left corner of the browser window). You may need to explicitly position the ancestor, even if you're just restating its default position, e.g., <code>position: static</code>.

<code>fixed</code> makes the element stay in position as the browser is scrolled up or down. This can be creepy and is rarely used.

<code>sticky</code> is similar to <code>relative</code> but the following elements are positioned as if the sticky element were in its static position. (Like a sticky note?)

<h2>Align Photos to Text, Not Text to Photos</h2>

You want a picture on the left and text on the right, with the text vertically aligned to the middle of the image. No matter what you do to position the text, the bottom of the text stays aligned to the bottom of the image.

This is because an image's default is the align to the same line as the text. Try changing the image's alignment:

	img {
	&nbsp;&nbsp;vertical-align: middle;
	}

The text should now align with the middle of the image.

<h2>Floats</h2>

<code>Float</code> enables positions items such as sidebars and images on the left or right side of a container,

	float: left;
	float: right;
	float: none;

	float: inherit;

Set the <code>width</code> after you set a <code>float</code> parameter.

Elements can float within floats.

There is no <code>float: center</code>.

<h3>Clear: and Clearfix</h3>

Floats remove elements from the HTML flow. If, for example, you have a header, some articles, and then a footer, and the articles float left or right, your footer will appear just below your header, behind your articles.

<a href="https://www.bootchkas.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-04-at-12.49.21-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-04-at-12.49.21-PM-1024x228.png" alt="Screen Shot 2015-05-04 at 12.49.21 PM" width="669" height="149" class="aligncenter size-large wp-image-1912" /></a>

clear: fixes this problem:

<blockquote>The clear CSS property specifies whether an element can be next to floating elements that precede it or must be moved down (cleared) below them. The clear property applies to both floating and non-floating elements.</blockquote>

	clear: none;
	clear: left;
	clear: right;
	clear: both;

	clear: inherit;

But instead of applying clear: to every element below floated elements, you can use a clearfix hack once. That sounds easy, but there are many clarify hacks.

uses :before and :after pseudo-elements to fix the problem once.

	.group:after {
	  content: "";
	  display: table;
	  clear: both;
	}

<h3>Inline-block vs Float</h3>

_Inline-block_ and _float_ are two ways to do CSS layout. There's something of a holy war between the two camps. Don't mix the two styles.

<ul>
<li>Inline-block leaves a space (one em) between blocks. Solutions include setting the body font size as 0 and setting descendant font sizes bigger. Other solutions include comments. </li>
<li>Float doesn't leaves a space. Float problems include collapsing borders, clearing. Use clearfix with floats.</li>
</ul>

<h2>The Flexbox Model</h2>

	display: flex;
	display: inline-flex;

The <em>flexbox</em> model makes responsive design easier. It solves many of the problems with floats, and is easier to use. But it's a new layout method and not widely supported by browsers.

Unlike the block layout model, in which everything flows left to right and top to bottom, the flexbox model can be set for right to left and bottom to top layouts.

See <a href="https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Flexible_boxes">https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Flexible_boxes</a>.

And then play with 

http://demo.agektmr.com/flexbox/