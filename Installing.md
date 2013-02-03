#### Uploading

1.	Grab the latest copy of Anchor, and put it on your Desktop or something.

2.	Open your FTP client, and create the folder you want to install Anchor in (if it already exists, just open the folder).

3.	Drag the files from your desktop into the folder you just selected.

4.	That’s done. Now what?

5.	This one’s a doddle. Simply navigate your way to the folder you just uploaded (in your web browser; if you uploaded it to /public_html/anchor, it’ll probably be at yoursite.com/anchor, for example), and click "Run the install". Then, follow the steps.

	**Making sure you know the MySQL details beforehand always helps, and is required by the installer. If you don’t know them, please speak to your webhost.**

##### Clean URLs

The installer tries to detect if you are running apache with mod_rewrite enabled, but sometimes if fails :(

If it worked you should now have a `.htaccess` file in your `/public_html/anchor` folder, if not and it should you can do this manually by copying the default one from `install/storage/htaccess.distro` and editing the `{base}` and `{index}` placeholders.