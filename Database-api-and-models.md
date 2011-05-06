The database layer is based on PDO, and consists of two libraries: `lib/Database.php` and `lib/Model.php`. The former provides a function-based wrapper around PDO with some convenience functions for common database query types. The latter provides a base to extend when creating models in your apps. Of course, functions from the former are always available when adding custom methods to your models.

## Connection

An initial database connection is created for you automatically in the global controller. The PDO object is saved to a global variable named `$db`. It also sets two PDO connection attributes as well:

    PDO::ATTR_ERRORMODE = PDO::ERRMODE_EXCEPTION
    PDO::ATTR_DEFAULT_FETCH_MODE = PDO::FETCH_OBJ

So if you use the PDO connection directly, be aware of those settings.

## lib/Database.php

There are a handful of useful functions here for direct SQL access to the database. These include:

### db_execute($sql, $params)

This executes an SQL query and returns true or false if it succeeded or failed. Use `db_error()` to retrieve the error upon failure. The following example also illustrates the different ways you can pass parameters to each of these functions.

```php
<?php

$res = db_execute ('insert into foo (id, name, other) values (null, ?, ?)', $name, $other);

// or

$res = db_execute (
    'insert into foo (id, name, other) values (null, ?, ?)',
    array ('name' => $name, 'other' => $other)
);

// or

$obj = new StdClass;
$obj->name = $name;
$obj->other = $other;

$res = db_execute ('insert into foo (id, name, other) values (null, ?, ?)', $obj);

?>
```

### db_fetch_array($sql, $params)

This executes an SQL query and returns the results as an array of objects. Will return false on error.

```php
<?php

foreach (db_fetch_array ('select * from foo') as $row) {
    echo $row->name;
}

?>
```

### db_single($sql, $params)

This executes an SQL query and returns the first result as an object. Will return false on error.

```php
<?php

$row = db_single ('select * from foo where id = ?', $id);
echo $row->name;

?>
```

### db_shift($sql, $params)

This executes an SQL query and returns the first column from the first object. Will return false on error.

```php
<?php

$name = db_shift ('select name from foo where id = ?', $id);
echo $name;

?>
```

### db_shift_array($sql, $params)

This executes an SQL query and returns the first column of the results as an array. Will return false on error.

```php
<?php

foreach (db_shift_array ('select name from foo') as $name) {
    echo $name;
}

?>
```

### db_pairs($sql, $params)

This executes an SQL query and returns the first column of the results as an array. Will return false on error.

```php
<?php

foreach (db_pairs ('select id, name from foo') as $id, $name) {
    echo $id . ' - ' . $name;
}

?>
```

### db_lastid()

This returns the last inserted id value from the last database query.

### db_error()

This returns the last error message, or false if there was no error, from the last database query.