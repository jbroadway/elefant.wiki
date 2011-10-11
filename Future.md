Work on 1.2 has started in the master branch (see the 1.0 branch for the stable release). Here are the things being done for 1.2:

* Add automatic caching to handlers (done)
* Wrap navigation in caching for improved performance (done)
* Automatically cache public pages without dynamic includes (done)
* Make admin UI rebrandable (done)
* Wysiwyg editor: Dynamic object to embed arbitrary HTML (done)
* MongoDB support via MongoModel class (#46, partly done)
* Wysiwyg editor: Make dynamic objects editable (#21)
* Sync uploaded files to S3 (#31)
* Translation app (#9)
* Upgrade core CMS through admin panel (#36)

Here are some additional ideas for future development:

* Custom access control/permissions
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
