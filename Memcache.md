Elefant creates a global `$memcache` object for you that you can also access directly in your handlers to add caching to your custom code. Even if Memcache isn't available, Elefant provides a fake object so you can feel free to hard-code caching into your handlers without worrying about compatibility. This helps eliminate a couple lines of code so caching becomes simply:

```php
<?php

$res = $memcache->get ('my_list');
if (! $res) {
    $res = db_fetch_array ('select * from foo');
    $memcache->set ('my_list', $res, 3600); // 1 hour
}

?>
```