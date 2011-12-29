Elefant creates a global `$memcache` object for you that you can also access directly in your handlers to add caching to your custom code. Even if Memcache isn't available, Elefant provides an alternative filesystem-based Cache object with a Memcache-compatible API so you can feel free to hard-code caching into your handlers without worrying about compatibility. This means caching is as simple as this:

```php
<?php

$res = $memcache->get ('my_list');
if (! $res) {
    $res = db_fetch_array ('select * from foo');
    $memcache->set ('my_list', $res, 3600); // 1 hour
}

?>
```

## Handler caching

In the master branch, where new development is underway for Elefant 1.2, there's a new handler caching feature that makes caching handlers a one-liner.

To cache a handler indefinitely, use:

```php
<?php

$this->cache = true;

?>
```

To cache for 5 minutes, use:

```php
<?php

$this->cache = 300;

?>
```

Should you need to reset the cache for a handler (from another handler, since the original is being cached), you can delete the cache for any handler via:

```php
<?php

$memcache->delete ('myapp_somehandler');

?>
```

The key name is simply `myapp/somehandler` with slashes converted to underscores.

> Note: Since the controller uses the `appname_handlername` naming convention for keys, you should choose a different naming convention for manual caching inside a handler. Adding an underscore to the start, e.g., `_appname_handlername`, works well and gives a visual cue that it's an internal cache key vs an automatic one.