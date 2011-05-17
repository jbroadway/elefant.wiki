By default, we set the `error_reporting` level to `E_ALL & ~E_NOTICE` and turn `display_errors` off. This is ideal for production servers, but less so for development. You can find these settings in the first couple lines of the front controller `index.php` file if you need to change them.

What I do for debugging is leave the settings alone and instead have a command terminal open listening to the Apache error log for updates, like this:

```bash
tail -F /var/log/apache2/error_log
```

The `-F` switch will cause it to update the terminal window with any new errors as they're logged, so you can see them as they happen.