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

It's also a good idea to set `$page->layout = false` so that the output of your command line script isn't passed through to a layout template.

## Command line utilities

Elefant provides a `./conf/elefant` utility script you can run from the command line that provides several useful functions for working with Elefant, including an installer, database exporter, backups, and app scaffolding.

For example:

```bash
$ ./conf/elefant build-app appname
```

To get a complete list of commands, simply run:

```bash
$ ./conf/elefant
```

This will show the following output:

```plain
== Elefant framework command line utility ==

Usage:

  $ cd /path/to/my/site
  $ elefant COMMAND

Commands:

  install                          Run the command line installer
  backup <path>                    Save a backup of the site and db
  export-db <file>                 Export the db to a file or STDOUT
  build-app <appname>              Build the scaffolding for an app
  build-translation <lang>         Build a translation index
  generate-password <length(8)>    Generate a random password
  encrypt-password <password>      Encrypt a password for the db
```
