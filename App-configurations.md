Configuration data for an app is contained in its `conf` folder. This can include general settings and also schemas and other data.

The main configurations used in your handlers should go in the `conf/config.php` file in your app, which should be formatted in INI format, like this:

```php
; <?php /*

[Appname]

setting_name = "value"

; */ ?>
```

## Accessing your settings

In any handler within your app, you can access the data in your `conf/config.php` file via the `$appconf` array made available through the controller. For example, to access the above value you would say:

```php
<?php

echo $appconf['Appname']['setting_name'];

?>
```

## Section names

The sections are used to organize your settings, and the names are completely up to you. Elefant doesn't currently make any special use of these, but may in the future reserve section names for its own purposes. For example, an `[Admin]` section might be used to gather data about any administrative handlers your app contains, so that it might include them in a general admin interface, or `[Cron]` might be used to to specify handlers and their frequency to be run via crontab. For now, these are simply ideas.