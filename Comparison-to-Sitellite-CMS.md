**Please note: This is still a very rough draft.**

Elefant was based on a lot of the same ideas behind [Sitellite](http://www.sitellite.org/), but updated based on what I felt were flaws or limitations in Sitellite's approach. Here is a comparison of some of the key aspects, for Sitellite app developers to use in porting apps to Elefant.

## Templates

Sitellite has two template languages: the XML-based XT for design templates (called layouts in Elefant), and SimpleTemplate (`.spt` files) for more concise templates used by boxes.

Elefant has one very simple but flexible template engine for everything. It looks closer to SimpleTemplate, but was inspired more by other template engines such as Django's, with several twists of its own. It caches templates to PHP files before running them, so it's also very fast. For more info, see [[Templates]].

Calling a SimpleTemplate in Sitellite:

```php
<?php

echo template_simple ('file.spt', $params);

?>
```

Calling a template in Elefant:

```php
<?php

echo $tpl->render ('myapp/template', $params);

?>
```

This would call the template `apps/myapp/views/template.html`.

## Database

Elefant borrows its core database functions directly from Sitellite, but doesn't include them all. It also doesn't use a class-based approach with function wrappers as Sitellite does, but instead opts for a completely function-based approach (using PDO behind-the-scenes). The functions Elefant supports are:

* `db_error()` - Return the last error message
* `db_execute()` - Execute and return boolean
* `db_fetch_array()` - Fetch an array of objects
* `db_lastid()` - Fetch the last inserted id
* `db_pairs()` - Fetch an associative array of two fields
* `db_shift()` - Fetch a single field from the first result
* `db_shift_array()` - Fetch an array of a single field
* `db_single()` - Fetch a single object

The PDO connection is stored in a global `$db` variable.

From here, the two diverge. Sitellite uses its collections with lots of introspection and layers, and Elefant opts for a very stripped down `Model` class (see [[Database API and models]]).

## Boxes vs handlers

Sitellite calls its handlers boxes. Elefant calls them handlers. In Sitellite, you can call one box from another via:

```php
<?php

echo loader_box ('app/box', $params);

?>
```

In Elefant, the equivalent is:

```php
<?php

echo $this->run ('app/handler', $params);

?>
```

### File naming

In both frameworks, apps live in their own folders. In Sitellite, this is in `inc/app` but in Elefant it's in `apps`.

Sitellite's boxes live in the `boxes` folder of an app, each having their own folder name, an `index.php` file, and other files such as `settings.php` for box chooser settings, and `access.php` for automatic access control.

Elefant is much simpler, just having files named after the handler name in a `handlers` folder. For example `apps/myapp/handlers/myhandler.php`.

### Parameters

In Sitellite, there is always a `$parameters` array of request values. In Elefant, there are simply the `$_GET` and `$_POST` superglobals. However, if parameters came from another handler, they will be in the `$data` array, and if they came from the URL (e.g., `/myapp/myhandler/param1/param2`) then they will be in a numeric array of parameters called `$this->params`. In the above example, `$this->params[0]` would contain "param1" because the earlier parts of the URL already matched the handler itself.

## Internationalization

Elefant borrows its main ideas here from Sitellite as well, but renames them. In Sitellite, to translate a string, you would use:

```
<?php

echo intl_get ('My string');

?>
```

In Elefant, you would say:

```
<?php

echo i18n_get ('My string');

?>
```