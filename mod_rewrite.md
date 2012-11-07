This article explains how to take away “index.php” from your URLs. However, it does NOT remove the need for Index.php, which is the front controller i.e. even though Index.php will not appear in the URL, it still needs to be present at the top level of your site.

You need to perform the following steps to get this working:

1. Create a .htaccess file to configure the rewrite engine
2. Set ‘index_page’ (`index` for 0.8+) to an empty string
3. Make sure your apache uses the mod_rewrite module
4. Make sure apache is configured to accept needed .htaccess directives
5. Restart apache and test

## 1. Create your .htaccess file

Create a new file named .htaccess and put it in your web directory

	<IfModule mod_rewrite.c>
		RewriteEngine On
		RewriteBase /

		# Checks to see if the user is attempting to access a valid file,
		# such as an image or css document, if this isn't true it sends the
		# request to index.php
		RewriteCond %{REQUEST_FILENAME} !-f
		RewriteCond %{REQUEST_FILENAME} !-d
		RewriteRule ^(.*)$ index.php/$1 [L]
	</IfModule>

	<IfModule !mod_rewrite.c>
		ErrorDocument 404 /index.php
	</IfModule> 

If your installation is not in the server root you will need to amend the RewriteBase line from “RewriteBase /” to “RewriteBase /folder/”

*Note: When using the above example on FastCGI systems it may be necessary to change the RewriteRule to include a question mark like so:*

	RewriteRule ^(.*)$ index.php?/$1 [L]

*If you intend to create pages with the same names as the folders you can use something like this:*

	<IfModule mod_rewrite.c>
		RewriteEngine On
		RewriteBase /

		# If the file has no size (folders and none existing files)
		# then rewrite to the index.php file
		RewriteCond %{REQUEST_FILENAME} !-s
		RewriteRule ^(.*)$ index.php/$1 [L]
	</IfModule>

	<IfModule !mod_rewrite.c>
		ErrorDocument 404 /index.php
	</IfModule> 

*one issue with this setup is when you need to access files in folders you will have to specify the full path e.g. `/upgrade/` becomes `/upgrade/index.php`*

## 2. Update your config.php file and set ‘index_page’ to an empty string

Open your config.php 

and find the line that assigns ‘index_page’  (`index` for 0.8+) a value, usually:

	'index_page' = "index.php",

and change it to:

	'index_page' = '',

Save the file.

## 3. Make sure your apache has mod_rewrite activated

This means that the apache must be configured to load the mod_rewrite module (or it might have it compiled-in). For module inclusion, usually you have to look for a line like this in httpd.conf or a file loaded by it (hint: use some quick file search utility to grep files with lines containing ‘rewrite’ string):

	LoadModule rewrite_module /usr/lib/apache2/modules/mod_rewrite.so 

If you’re running Apache2 type `a2enmod` in the console and when prompted `rewrite` to enable mod_rewrite.

On a Windows machine this line might look this way:

	LoadModule rewrite_module modules/mod_rewrite.so 

If it is commented out (# in front), make sure to uncomment it and save the file. Checking if the corresponding module exists may be a good idea as well (but it usually does).

## 4. Make sure apache accepts needed .htaccess directives

This means that apache is explicitly configured to allow .htaccess files to override those directives that you use in your .htaccess file from step 1. above.

It seems to be sufficient if you add these two lines to your <Directory> section where you configure the document root for your CI application:

	<Directory "/some/absolute/path/htdocs">
		...
		Options FollowSymLinks
		AllowOverride FileInfo
		...  
	</Directory> 

There might be other Options listed, just make sure you have FollowSymLinks as well.

Should you get a 500 Internal Server Error, try the following syntax:

	<Directory "/some/absolute/path/htdocs">
		Options Indexes Includes FollowSymLinks MultiViews
		AllowOverride AuthConfig FileInfo
		Order allow,deny
		Allow from all
	</Directory> 

## 5. Restart apache and test your application

Works? Congratulations!

Doesn’t work? Ehrrr… well, do not give up; equip yourself with patience, double check all steps above and if it still does not work, post on the forum giving all details of your setup.