Elefant has a default error handler setting that points to `admin/error`, but that you can alternately point to your own custom error handler. The handler must accept 3 data values: code, title, and message. Here's how to trigger an error in your other handlers:

```php
<?php

// some logic
if (! $do->something ()) {
    // trigger an error
    echo $this->error (404, 'Page not found', 'How embarrassing, we could not find the page you wanted.');
    return;
}

?>
```

Make sure to echo the output and return after, or the error message body will not be displayed. The above will display a 404 error message to the end user.

## Error reporting

By default, we set the `error_reporting` level to `E_ALL & ~E_NOTICE` and turn `display_errors` off. This is ideal for production servers, but less so for development. You can enable debugging in the `conf/config.php` file and Elefant will display a detailed trace of errors including highlights of the relevant source code.

What I also do for debugging is leave the settings alone and instead have a command terminal open listening to the Apache error log for updates, like this:

```bash
tail -F /var/log/apache2/error_log
```

The `-F` switch will cause it to update the terminal window with any new errors as they're logged, so you can see them as they happen.

To log a custom error to the error log for debugging, use:

```php
error_log ('Error message');
```
