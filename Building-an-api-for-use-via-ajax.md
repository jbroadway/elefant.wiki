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

Now whenever someone accesses our API, it will be at `/api/v1/*` or `/api/v2/*` making it easy to provide backwards compatibility.