This is based on `WAMP SERVER (32 BITS & PHP 5.3) 2.2E` running on windows 7 ultimate (x86).

Make sure you have the [MS Visual C++ package](http://www.microsoft.com/en-us/download/details.aspx?id=8328) installed before installing wamp.


If that all went well, fire up your browser and nagigate to `localhost` and you should see a screen that looks like [this](http://d.pr/i/H0yP).

Next [download](https://github.com/anchorcms/anchor-cms/archive/master.zip) a copy of Anchor and extract/copy to your wamp `www` folder like [so](http://d.pr/i/lj5z).

Now enter the url of the folder you created where anchor is located, you should see this [welcome screen](http://d.pr/i/Mk64). If not then please post a new discussion on the forums with all the details of your setup.

Next we create the mysql database before we continue with the installer. Navigate to `localhost/phpmyadmin` click the tab `Database` enter a new name such as `anchor` and click create.

Now return to the installer and continue through it, on the `Site Matedata` part you will see a `Site Path` field. If you created a folder for anchor so its url looks like `localhost/acnhor` the site path should be that folder name. If you placed it in another folder so the url looks like `localhost/anchor/public` the site path will be `/anchor/public`. Please make sure this is correct.

Fill in your account info and click `complete`. You should now see the [install complete](http://d.pr/i/pRuT) page, if you didnt, please post a new discussion on the forums with all the details of your setup.
