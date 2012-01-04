Work on 1.2 has been moving steadily in the master branch (see the 1.0 branch for the stable release). Here are the things being done for 1.2:

* Add automatic caching to handlers (done)
* Add support for chunked transfer encoding (done)
* Wrap navigation in caching for improved performance (done)
* Automatically cache public pages without dynamic includes (done)
* Make admin UI rebrandable (done)
* Wysiwyg editor: Dynamic object to embed arbitrary HTML (done)
* MongoDB support via MongoModel class (done)
* Environment switching (dev, staging, prod) (done)
* Update notices in the admin toolbar (done)
* `./conf/elefant export-db` command (done)
* `./conf/elefant backup` command (done)
* New Restful class makes creating REST APIs much easier/cleaner (done)
* Link dialog can now browse uploaded files (done)
* Dynamic objects includes embedding mp3, mp4, and flash (done)
* Browser detection, and mobile version of default layout (done)
* Support for the PHP 5.4 built-in web server (done)
* Support for PostgreSQL as a database (done)
* Caching to filesystem if Memcache is unavailable (done)
* Added subfolder support ([done via modified front controller](http://www.elefantcms.com/forum/discussion/26/subfolder-installation-support/p1))
* Lots of other minor improvements and fixes

Here is a list of planned features for a 1.4 release:

* Wysiwyg editor: Make dynamic objects editable ([#21](https://github.com/jbroadway/elefant/issues/21))
* Quick inline edit mode ([#47](https://github.com/jbroadway/elefant/issues/47))
* Sync uploaded files to S3 ([#31](https://github.com/jbroadway/elefant/issues/31))
* Translation editing app ([#9](https://github.com/jbroadway/elefant/issues/9))
* `./conf/elefant upgrade` site upgrade utility ([#36](https://github.com/jbroadway/elefant/issues/36))

We're always looking for help, so if you see something you'd like to work on, please jump in!

## Custom Apps

[Click here](http://www.elefantcms.com/shared-apps) for a list of existing Elefant apps.

Here are some ideas for utilities and apps that could be built on Elefant:

* Blog/site importers:
  * Wordpress
  * Movable Type
  * TextPattern
  * Posterous
  * Tumblr
  * Drupal
  * Joomla
  * Blogger/blogspot (done)
* News
  * Basic
  * With HN-style ranking
* Shopping cart
* Banners/ads
* Chat
* Forum
* Polls
* Reusable UI elements:
  * Microformats
  * Ratings
* Custom access control/permissions
* Support for more cloud services