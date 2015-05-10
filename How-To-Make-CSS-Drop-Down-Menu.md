Drop-down menus use several interesting CSS "tricks."

First, the pseudo-class :hover is needed. This creates a new class when the user hovers the mouse over the top-menu item. The class can have different CSS values then the default class. The default value hides the drop-down menu; the value changes to visible when the user hovers the mouse over the top menu. 

Selecting the top-menu item can be another "trick."  Using the pseudo-class <code>:nth-of-type()</code> enables easy selection of the first, second, third, etc. menu option.

Lastly, a positioning "trick" is needed to get the drop-down menu under it's top-menu item. The drop-down menu must be styled with <code>position: absolute;</code>. This positions the element relative to its closest positioned ancestor (its top-menu item). The top-menu items must be set to <code>position: relative</code> to explicitly set their positions, i.e., if you don't explicitly set these positions then the submenu will position itself absolute to <code>&lt;body&gt;</code> or something. (For reasons I don't understand, using <code>position: static</code> makes the submenu horizontal.)

<h2>Semantic HTML</h2>

What to HTML elements should you use for your top-menu and drop-down menu? &lt;ul&gt; and &lt;ul&gt; aren't semantic. &lt;nav&gt; is semantic and should be used for the entire code block. You could use  &lt;button&gt; for the top-menu items and &lt;menu&gt; for the drop-down items; or you could use &lt;menu&gt; for the top-menu items and &lt;submenu&gt; for the drop-down items.

<h2>How To Hide and Reveal the Submenu</h2>

You have several possibilities to hide and reveal the submenu:

	visibility: hidden;
	visibility: visible;

	display: none;
	display: block;

	opacity: 0;
	opacity: 1;

<code>visibility: hidden;</code> leaves a blank space. <code>display: none;</code> doesn't leave a blank space so seems like a better choice.

<h2>Selecting the Top-Menu Item</h2>

You could give each top-menu item a class, and use a class selector. But if our goal includes making our code reusable it'd be better to not use classes, and instead use an element selector.

<code>nav > button:nth-of-type(2)</code>

should select the second <code>button</code> that is a child of <code>nav</code>. The child combinator (<code>></code>) eliminates the possibility of selecting grandchildren buttons.

Other possibilities include:

<code>nav + button</code>

selects the second button. This isn't useful for selecting the first or third, etc. button.

<h2>Combining Pseudo-Class Selectors</h2>

We want to use two pseudo-classes: button:hover and button:nth-of-type(2). We'll use the <em>and combinator</em>:

	nav > button:nth-of-type(2):hover

<h2>Positioning the Sub-Menu</h2>

With <code>static</code> (default) positioning, the submenus will all go to the left side of the box, i.e., below the first top-menu button. Instead we want to position the sub-menu below it's top-menu button. To do this we need to use 

<code>position: absolute;</code>

We also need to make each submenu the immediate child of its top-menu button.