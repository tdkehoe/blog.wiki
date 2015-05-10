Amazon S3 (Simple Storage Service) is an online file storage web service. It was designed particularly for web developers to have a fast server for web development.

Amazon S3 doesn't use FTP. Rather, it uses something else (what?).

Amazon S3 can be accessed from the terminal command line using Cyberduck, or via various desktop apps including Cyberduck and Captain FTP.

To connect to Amazon S3 you need three items:

<ul>
<li>Access Key</li>
<li>Secret Access Key</li>
<li>Bucket Name</li>
</ul>

<h2>Viewing an Amazon S3 Website</h2>

An Amazon S3 URL is in the form

<code>bucket_name.s3-server_name.amazonaws.com/project_directory/index.html</code>

For example, to view my website, go to

<code>http://g8-websites.s3-website-us-west-2.amazonaws.com/thomaskehoe/index.html</code>

<h2>Cyberduck</h2>

A Command Line Interface (CLI) for Cyberduck is available from https://duck.sh. To install Cyberduck:

<code>brew install duck</code>

Documentation for the CLI is at https://trac.cyberduck.io/wiki/help/en/howto/cli.

To upload to Amazon S3:

<code>duck -u access_key_ID -p secret_access_key --upload s3://bucket_name ~/directory/subdirectory</code>

My bucket_name is g8-websites/thomaskehoe.

To see the contents of a bucket:

<code>duck -u access_key_ID -p secret_access_key --upload s3://bucket_name< -l</code>

<h2>Captain FTP</h2>