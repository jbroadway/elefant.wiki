Here are some tutorials on how to use the various parts of PinkElefant:

* [[Page routing and handler basics]]
* [[Database API and models]]
* [[Templates]]
* [[Forms and input validation]]
* [[Custom user authentication]]
* [[Building a REST API for use via AJAX]]
* [[Autoloading]]

## Folder layout

### .htaccess

Rewrites and permissions for the Apache web server.

### apps

Your apps go here. Each app gets its own folder structure that looks like this:

* apps
    * appname
        * conf
        * forms
        * handlers
        * lib
        * models
        * views

### cache

Templates rendered to PHP are saved here.

### conf

Global configurations including database connection info.

### css

Global CSS files.

### index.php

This is the front-end controller, or request router.

### js

Global Javascript files.

### layouts

Design layouts/templates go here.

### lib

These are the main libraries that form the core of the framework.

### nginx.conf

Rewrites and permissions for the Nginx web server.

### README.md

The main README file.

### tests

Unit tests written using PHPUnit.