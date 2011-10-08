## Step 1. Create your app

On the command line, run the following commands:

```bash
$ cd /path/to/your/site
$ ./conf/elefant build-app hello
```

This will create the directory structure for your new app.

## Step 2. Edit your handler

Open the file `apps/hello/handlers/index.php` and add this code:

```php
<?php

// get the named the parameter from the URL
list ($name) = $this->params;

// send the request on to the view
echo $tpl->render ('hello/index', array ('name' => $name));

?>
```

## Step 3. Edit the view

Open the file `apps/hello/views/index.html` and add this code:

```html
<p>Hello {{ name }}</p>
```

You can now go to the URL `/hello/John` on your site and you should see the output `<p>Hello John</p>`.