Let's make a generic API based on the `Mytable` model created on the [[Database API and models]] page. To start, create a new app:

```bash
cd /path/to/site
php conf/make.php api
```

## Preventing template/layout output

Open the `apps/api/handlers/index.php` file and add the following to the top:

```php
<?php

$page->template = false;

?>
```

Any request sent to `/api` or `/api/*` will route to this handler and we can simply use `echo json_encode()` to format our output.

## Versioning

It's a good idea to version your API if you're exposing it to the public, since you may not have control over updates to 3rd-party clients using it. To do this, we simply create a handler for each new version named `v1.php`, `v2.php`, etc. Then we can adjust our main handler to refer to the most current version like this:

```php
<?php

$page->template = false;

$latest = 'v1';

header ('Location: /api/' . $latest);
exit;

?>
```

Now whenever someone accesses our API, it will be at `/api/v1/*` or `/api/v2/*` making it easy to provide backwards compatibility. Now let's implement our API at `v1.php`.

## Two structures

There are two ways we can implement our API: In one larger file with a switch, or separated into one file per method. We'll start with one big file, then look at how we can split it into separate handlers after.

In `v1.php`:

```php
<?php

$page->template = false;

switch ($this->params[0]) {
    case 'all':
        $out = new Mytable ()->fetch_assoc ();
        break;
    case 'item':
        $out = new Mytable ($this->params[1]);
        break;
}

echo json_encode ($out);

?>
```

We now have two API methods we can use to retrieve data:

### /api/v1/all

Retrieve all items from `mytable`.

### /api/v1/item/123

Retrieve an individual item from `mytable`.
