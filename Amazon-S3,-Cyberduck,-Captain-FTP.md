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

<code><em>bucket_name</em>.s3<em>-server_name</em>.amazonaws.com/<em>project_directory/index.html</em></code>

For example, to view my website, go to

<code>http://g8-websites.s3-website-us-west-2.amazonaws.com/thomaskehoe/index.html</code>

<h2>Cyberduck</h2>

A Command Line Interface (CLI) for Cyberduck is available from https://duck.sh. To install Cyberduck:

<code>brew install duck</code>

Documentation for the CLI is at https://trac.cyberduck.io/wiki/help/en/howto/cli.

To upload to Amazon S3:

<code>duck -u <em>access_key_ID</em> -p <em>secret_access_key</em> --upload s3://<em>bucket_name</em> ~/directory/subdirectory</code>

My bucket_name is g8-websites/thomaskehoe.

To see the contents of a bucket:

<code>duck -u <em>access_key_ID</em> -p <em>secret_access_key</em> --upload s3://<em>bucket_name</em> -l</code>

<h2>Captain FTP</h2>