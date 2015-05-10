The Galvanize instructors want us to use the terminal for everything, and never use the Mac GUI or desktop apps. IMHO, one of the great things about computers is there's (at least) two ways to do everything. My plan is to learn two ways to do everything: Git from the command line and the Github desktop app, Cyberduck from the command line and the Cyberduck app, Cyberduck and FTP, etc. What are the advantages of learning two ways to of stuff?
<ul>
	<li>If something doesn't work, do it the other way. E.g., you use Darwin (Apple's version of UNIX) and then you use LINUX or Windows UNIX, a non-standard UNIX command. e.g., <strong>open</strong>, won't work.</li>
	<li>If you've forgotten how to do it one way, you know a second way to do it. Not that you'd ever forget how to write a UNIX command. :-)</li>
	<li>If you learn two ways to do something, you'll likely learn something else. E.g., while looking for a menu item in a desktop app, you see another menu item that you were unaware of when using the terminal.</li>
	<li>Better learning. Some people are more visual learners, some are more auditory learners, and some are more kinesthetic (movement) learners. According to Dawna Marcova's book <em>The Open Mind</em>, we're present (taking in information) in one mode but to convert information to knowledge we have to switch to a second mode, and to commit to long-term memory, or to experience deep insights, the third mode must also be used.</li>
	<li>Better problem-solving. If I'm stuck on a problem, switching to an alternative approach can make the problem (and its solution) obvious. For example, when a website can't find a resource file, but you see that the file is in the correct directory, switch from the terminal to the GUI. <em>Whoops, my directory</em> website <em>has a subdirectory named</em> website<em>!</em></li>
	<li>Faster, easier. Sometimes the terminal is faster and easier, and sometimes the GUI or a desktop app is faster and easier. It depends what you're doing.</li>
	<li>Safer. For example, I type <strong>rm -rf my_directory</strong> to remove a directory and its contents. But what if I'm tired or distracted or my finger slips and I type <strong>rm -rf</strong>? (That command erases your system drive, i.e., turns your computer into a brick.) In the Mac GUI I drag a folder to the Trash, or use <em>File &gt; Move to Trash</em>. If I made a mistake, I can take it out of the Trash. And nothing in the Mac GUI will erase the system drive while it's booted.</li>
</ul>
<a href="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-25-at-7.20.09-PM.png"><img class="alignleft size-full wp-image-1633" src="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-25-at-7.20.09-PM.png" alt="Screen Shot 2015-04-25 at 7.20.09 PM" width="836" height="490" /></a>

And there's more than one terminal. I plan to learn iTerm2, and see what features it has that the Mac terminal app lacks.

<hr />

The rest of this post is UNIX commands that I use. Wikipedia has a full <a href="http://en.wikipedia.org/wiki/List_of_Unix_commands">list of UNIX commands</a>.

<h2>General</h2>

The <strong>tab</strong> key completes a partially typed command.

The <strong>up</strong> and <strong>down</strong> arrow keys scroll through previous commands.

The first part of a UNIX command is the <em>program</em>, the second part is the <em>argument</em>.

<h2>Viewing File Contents</h2>
<strong>cat</strong> - <em>catenate</em> - merges several files into a single file:

<strong>cat file1 file2 file3 &gt; bigfile</strong>

I remember in 1983 Ken Lindsay explaining to me that <em>concatenate</em> means to tie ropes end to end to make a longer rope. (<em>Catenate</em> and <em>concatenate</em> mean the same thing.) But that's not what <strong>cat</strong> is usually used for. If you provide only one filename:

<strong>cat file.name</strong>

then cat displays the file on your screen. <strong>cat</strong> can also be used for copying files, and for many other purposes. Perhaps it's called <strong>cat</strong> because it has nine lives?

<strong>more file.name</strong> - displays a file a page at a time - Written in 1978 by Daniel Halbert.
<strong>less file.name</strong> - an improved version of <strong>more</strong>. Programmers complained that <strong>more</strong> lacks the ability to move back or up to view previous pages of a file. Mark Nudelman wrote <strong>less</strong> in 1983-85 to do this. This led to various jokes such as "less > more."

<strong>echo string</strong> - prints the string to the screen and adds a newline character after it
<strong>echo -n string</strong> - prints the string to the screen without a newline character
<strong>echo</strong> doesn't display files, it just displays a string from the command.

<h2>Viewing Directory Contents</h2>

<strong>ls</strong> - <em>list</em> - lists the files in a directory
<strong>ls -a</strong> - <em>list all</em> - displays all files including hidden files (hidden files begin with ".")
<strong>ls -l</strong> - <em>list long</em> - displays files with permissions, dates, etc.
<strong>ls -t</strong> - <em>list by time</em> - sorts the files by modification time.
<strong>ls -h</strong> - <em>list human-readable file sizes</em> - shows files sizes in human-readable format.

<strong>ls --color</strong> displays different file types with different colors in some UNIX environments, but not Darwin. Maybe iTerm2 can do this?

<h2>Directory Navigation</h2>

<strong>pwd</strong> - print working directory - displays what directory you're in, and its path.

<strong>tree</strong> - displays files and subdirectories.

<strong>cd subdirectory</strong> - <em>change directory</em> - move to a subdirectory
<strong>cd ..</strong> - move to the parent directory
<strong>cd ~</strong> - move to home directory.
<strong>cd ~/directory/subdirectory</strong> - move to a directory somewhere else in the system

<strong>pushd</strong> - <em>push directory</em> - remembers your current working directory and moves you to another directory
<strong>popd</strong> - <em>pop directory</em> - returns to the remembered working directory

<strong>open subdirectory</strong> - opens a subdirectory into a folder window.
The Mac app <strong>ShellTo</strong> opens a terminal window from a folder, i.e., is the opposite of <strong>open subdirectory</strong>.

<h2>Opening Files and Websites</h2>
<strong>Open</strong> does more than open folder windows:

<strong>open file.name</strong> - open a file in its default app
<strong>open -a "Application" file.name</strong> - open a file using a different app
<strong>open http://www.website.com</strong> - opens a website

Open is Darwin, not standard UNIX.

<h2>File Operations</h2>

<strong>touch file.name</strong> - updates the access and/or modification date to the current time. Also creates a new file if the file doesn't exist. Flags can set the dates to match another file.

<strong>rm file.name</strong> - <em>remove</em> - deletes a file. Your file doesn't go in the Trash. It's gone forever.

<strong>cp oldfile.name newfile.name</strong> - <em>copy</em> - duplicates the file

<strong>mv oldfile.name newfile.name</strong> - move - changes a file's name

<strong>chmod</strong> - <em>change mode</em> - changes permissions. You can also do this with <em>File &gt; Get Info</em>.

<strong>chown</strong> - <em>change ownership</em>

<strong>diff file1 file 2</strong> - <em>difference</em> - displays the differences between two files

<strong>zip</strong> - compresses files. You can also right-click on the file and choose "Compress <filename>." This doesn't work from the "All My Files" window.
<strong>unzip</strong> - uncompresses files

<strong>wget http://www.example.com/</strong> - <em>World Wide Web get</em> - gets files from websites. Not a standard UNIX command, needs to be installed.

<h1>Directory Operations</h1>

<strong>mkdir</strong> - make directory - creates a directory.
<strong>mkdir -p</strong> - make directory - creates a directory with parent directories.

<strong>rmdir</strong> - remove directory - removes an empty directory.
<strong>rm -rf directory</strong> - remove directory - removes a non-empty directory and its contents. It's safer to do this from the Mac GUI.

<strong>cp -R my_directory/ new_directory</strong> - copies a directory and its contents

<h2>Shell Operations</h2>

<strong>env</strong> - <em>environment</em> - prints environmental variables, e.g., the terminal program you're using, the shell you're using, etc. 
<strong>set</strong> - set environmental variables.

<strong>export</strong> - <em>environment</em> - export or set an environmental variable, e.g., the terminal program you're using, the shell you're using, etc. 

<strong>exit</strong> - exit the shell.

<h2>Network Operations</h2>

<strong>hostname</strong> - prints the computer's name on the network

<h2>Searches</h2>

<strong>grep</strong> - <em>globally search a regular expression and print</em> - a utility for searching files for matching characters, strings, wild cards, etc. 

<strong>find</strong> - finds files. You can also use Spotlight.

<h2>Documentation</h2>

<strong>man command</strong> - displays manual page for that command. The manual page opens in the vi editor. To get out of vi, type <strong>q</strong>.

<strong>apropos something</strong> - utility for finding a manual page about something. Not a standard UNIX command.

<h2>Editors</h2>

<strong>vi</strong> - visual editor. To get out of <strong>vi</strong>, type <strong>:</strong> (to exit to the ex editor) then <strong>q</strong> (quit if no changes were made), or <strong>q!</strong> (quit without saving changes), or <strong>wq</strong> (write and quit).

<h2>Miscellaneous Commands</h2>

<strong>xargs</strong> - execute arguments - ?

<strong>hash</strong> - prints every available command, and where it is located.

<strong>sudo</strong> - <em>super user do this</em> - tells the super user to do a command that the user doesn't have permission to do. <strong>Sudo</strong> will then prompt for a password.

<strong>&&</strong> - puts two commands on one line.

And my favorite...

<strong>kill</strong> - terminates processes
<strong>kill -9</strong> - This terminates processes really dead. Someday I'll write a detective novel about UNIX programmers, and call it <em>Kill -9</em>.