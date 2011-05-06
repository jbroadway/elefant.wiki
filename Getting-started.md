1. Download the latest release or source from GitHub:

http://github.com/jbroadway/elefant

2. Unzip the source into a site root somewhere. No sub-folder support, use sub-domains instead.

3. Change the permissions on the `cache` folder to 0777 recursively. Do this for `conf` as well if you're using SQLite.

4. Edit `conf/config.php` and add your database connection info and other settings.

5. Run the appropriate `conf/install_*sql` for your database. For SQLite, use `php conf/createdb.php` to create it with PHP's SQLite driver, so the versions are correct.

6. Go to your site in a browser and see that it worked. You should see a basic welcome page if all went well.

7. Go to `/admin` in your new site and log in with the master username/password from your global configuration. This is a really really basic admin area for editing web pages. It exists to give you some example code to read and help you get started, and if you want to improve on it and contribute that back to the project, I will love you forever :)

8. Edit `layouts/default.html` and add your site stylings.

9. Create an app using `php conf/make.php myapp` and write some models/handlers/views. Lather, rinse, repeat.

10. This GitHub site is the place to go for issues and info. If there's a need, I'll make a Posterous Group for it as well, so let me know if you think that would be good to have.

Enjoy!