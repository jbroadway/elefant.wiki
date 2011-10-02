Work on 1.2 has started in the master branch (see the 1.0 branch for the stable release). Here are the things being done for 1.2:

* Database replication support (done)
* Consolidate cli scripts into `./conf/elefant` script (done)
* Improved HTTPS checking (done)
* Wrap navigation in caching for improved performance (#33)
* Make admin UI rebrandable (#39)
* Sync uploaded files to S3 (#31)
* Wysiwyg editor: Make dynamic objects editable (#21)
* Translation app (#9)
* Upgrade core CMS through admin panel (#36)

Here are some additional ideas for future development:

* MongoDB in Model
* Access control/permissions
* Other forms of support for cloud services

## Reusable/utility apps

Here are some ideas for apps that could be built on Elefant as reusable/generic utility components to be shared between developers:

* News
  * Basic
  * With HN-style ranking
* Shopping cart
* Translation file management
* Banners/ads
* Chat
* Forum
* Polls
* Form/survey builder
* Reusable UI elements:
  * Analytics
  * Microformats
  * Ratings
