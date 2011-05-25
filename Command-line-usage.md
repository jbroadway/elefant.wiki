To call a script from the command line, use the following syntax:

```bash
php index.php appname/handler
```

If your handler must run only under the command line and not be accessible to web browsers, you can do the following check in PHP:

```php
<?php

if (! $this->cli) {
    die ('Must be run from cli');
}

?>
```

It's also a good idea to set `$page->template = false` so that the output of your command line script isn't passed through to a layout template.