When someone is looking over your shoulder and you want to impress them with your coding speed, go to <a href="http://hackertyper.net/">http://hackertyper.net/</a>. Start typing furiously and see how fast code appears! Then start chatting without slowing down. Type with one hand while drinking a glass of water!

Alternatively, use the <a href="https://atom.io/">Atom text editor</a>. The editor is rich with keyboard <em>shortcuts</em>, <em>snippets</em>, <em>autocompletes</em>, and other tools to increase your productivity.

<h2>Panes</h2>
Are you working on index.html and styles.css at the same time? Split your screen into two panes. In the menu, go to 

<code>View > Panes > Split Right</code>

You can now open a file in each pane. Note that the menu doesn't show any keyboard shortcuts for opening windows. The documentation says that <code>⌘-k</code> opens panes but it doesn't work.

To close a window the keyboard shortcut is <em>kill window</em>:

<code>⌘ kw</code>  or  <code>⌘ wk</code> (easier to type) <em>command-wk</em> kill window

<h3>Preview Panes</h3>

Atom can also preview certain file types in a right pane. For example, you can open a readme.md file in a right pane. You can view an image or even preview a website (very small)!

Select the file in the left column of open files and type:

<code>⇪ control M</code> <em>shift-control-m</em> preview file in new pane

<h2>Snippets</h2>
Snippets are easy. You type a word or a few letters, then the <code>TAB</code> key, and Atom completes your word or phrase. Snippets only work in file types for which you have a language package installed, and your file has been saved with the appropriate suffix. For example, if you open a new file and save it with the name <em>index.html</em> you will get HTML snippets. If you type <code>html TAB</code>, than Atom fills out the <em>html</em>, <em>head</em>, <em>body</em>, etc. tags. (I haven't found an HTML5 snippet with <em>doctype</em>, etc.)

<code>⇪ option S</code> <em>shift-option-s</em> shows available snippets

<code>html</code> populates <em>html</em>, <em>head</em>, <em>body</em>, etc. tags

<code>lorem</code> populates "Lorem ipsum dolor sit amet..."

<h2>Autocomplete</h2>

<code>control-space</code> autocompletes words, searching your document for words with the same initial letters. Use this to autocomplete your class names, etc.

<h2>Folding</h2>

To get an overview of your file you can <em>fold</em> elements or blocks of code into single lines. If you move your mouse into the vertical gutter between the line numbers and your code, on the first line of an element you'll see a little v-shaped gray downward arrow. If you click this your code vanishes! 

Note that a little icon appears on the right of the line of code. It's a gray oval with three black dots. Click that to make your code reappear.

<a href="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-30-at-2.56.45-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-30-at-2.56.45-PM.png" alt="Screen Shot 2015-04-30 at 2.56.45 PM" width="364" height="116" class="aligncenter size-full wp-image-1791" /></a>

<h2>Keyboard Shortcuts</h2>
There are a zillion keyboard shortcuts. To find them use the Command Palette:

<code>⇪ ⌘ P</code> <em>shift-command-p</em>

The Command Palette show you every command available to you. Look here when you want to learn a new keyboard shortcut or menu item.

<h3>Indent and Outdent</h3>

<code>⌘ ]</code> <em>command-]</em> indent

<code>⌘ [</code> <em>command-[</em> outdent

<h3>Comments</h3>

<code>⌘ /</code> <em>command-forward_slash</em> comments a line (not a word), toggles off comments too

<h3>Select Stuff</h3>

<code>⌘ L</code> <em>command-l</em> select a line, repeat to select each line below (double-clicking also selects a line)

<code>⌘ A</code> <em>command-a</em> select all (the entire file line)

<code>⇪ control W</code> <em>shift-control-w</em> select a word (doesn't repeat for following words)

<code>⇪ ←</code> <em>shift-left arrow</em> select character to the left (repeat for preceding characters)

<code>⇪ →</code> <em>shift-right arrow</em> select character to the right (repeat for following characters)

<h3>Delete Stuff</h3>

??? delete line

<em>option-delete</em> delete to beginning of word

??? delete to end of line

??? delete to end of word

<em>I will post more here as I learn them.</em>

<h2>Git Shortcuts</h2>
The <code>language-git</code> and <code>status-ba</code>r packages should be installed be default. These provide Git support and show Git status in the status bar (the bottom right of the screen).

<em>I will post these here as I learn them.</em>

<h2>Uninstalling Atom</h2>
If Atom starts crashing, for example, after you install a package, you can do a full uninstall from the terminal. Simply dragging the application to the trash isn't a complete uninstall, there are many more Atom files scattered around your hard drive. Instructions are at the <em>bottom</em> of this discussion: <a href="https://discuss.atom.io/t/how-to-completely-uninstall-atom-for-mac/9084">https://discuss.atom.io/t/how-to-completely-uninstall-atom-for-mac/9084</a>. Be sure to use the instructions at the bottom (December 2014), not at the top of the discussion (May 2014).