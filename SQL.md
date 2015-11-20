#Installing MySQL

Oracle bought MySQL. The MySQL home page tries to sell you the enterprise version for $10,000. Look for the free "community" version: http://dev.mysql.com/downloads/mysql/

For OS X you have a choice of a .tar package or a .dmg package.

A .tar package can be installed with curl.

A .dmg package installs with the Macintosh installer.

After installing the software, look in your System Preferences for the MySQL Preference Pane. You may need to download and install this from here: https://dev.mysql.com/doc/refman/5.7/en/osx-installation-prefpane.html

Click the MySQL Preference Pane to start the server.

In the terminal set up the path. These commands should work:

```
alias mysql=/usr/local/mysql/bin/mysql
alias mysqladmin=/usr/local/mysql/bin/mysqladmin
```


