1\. Download the latest release or source from [[http://github.com/jbroadway/elefant]] and unzip it into a site root somewhere. No sub-folder support, use sub-domains instead. For help setting up a subdomain on your development machine, see [[Setting up a Virtualhost for your site]].

> If you're using the Apache web server, make sure you copy the `.htaccess` file from the download as well. If you don't see it in the folder, you can download a copy [from here](https://raw.github.com/jbroadway/elefant/master/.htaccess). If you're unsure, copy it anyway to be safe.

2\. Change the permissions on the `cache`, `conf`, `css`, `files`, `install`, and `layouts` folders to 0777 recursively.

> If you're using the command-line, use the following command:

```bash
chmod -R 777 cache conf css files install layouts
```

> Or if you're using FTP, right-click each folder to set its permissions. Make sure to click the option that says something to the effect of "Also change permissions on files inside this folder." For example in [Transmit](http://panic.com/transmit/) on the Mac, right-click the folders and choose "Get Info", then under "Permissions" check off all the boxes, then click "Apply to enclosed items." Using [FlashFXP](http://flashfxp.com/) on Windows, you would right-click the folders and choose "Attributes (CHMOD)", check off all the boxes, then click "Apply changes recursively to sub-folders and files".

### Web installer

3\. Go to `/install/` on your site to run the web-based installer. This will guide you through the rest of the process.

### Alternate command-line installer

3\. Edit `conf/config.php` and add your database connection info and default site info.

4\. Run the command `php conf/createdb.php` to create the default database tables for the built-in apps. This will output an initial username and password for you to use in the admin area.

> 1.1 Note: The command in step 4 becomes `./conf/elefant install`.

## Next Steps

1. Go to your site in a browser and see that it worked. You should see a basic website and welcome page if all went well.

2. Go to `/admin` in your new site and log in with the username and password from step 4.

3. Edit `layouts/default.html` and add your site stylings.

4. Create an app using `php conf/make.php myapp` and write some models/handlers/views. You can also find existing apps written by others [here](http://www.elefantcms.com/shared-apps).

> Note for 1.1: The command in step 4 becomes `./conf/elefant build-app myapp`.

The GitHub page is the place to go for issues and info. You can also post questions and other discussion about Elefant on our [discussion forum](http://www.elefantcms.com/forum/).

Enjoy!