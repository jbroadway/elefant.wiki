The database layer is based on PDO, and consists of two libraries: `lib/Database.php` and `lib/Model.php`. The former provides a set of wrapper functions around PDO for common database query types. The latter provides a base class to extend when creating models to contain the logic for your apps. Of course, functions from the former are always available when adding custom methods to your models, but you'll likely interface with the database mostly through the Model API.

## Connection

Database connections are created for you automatically in the global controller, from the settings in `conf/config.php`. The PDO connections are saved to a global array named `$db_list`. It also sets two PDO connection attributes as well:

    PDO::ATTR_ERRORMODE = PDO::ERRMODE_EXCEPTION
    PDO::ATTR_DEFAULT_FETCH_MODE = PDO::FETCH_OBJ

So if you use the PDO connection directly, be aware of those settings.

### Replication support

Elefant transparently supports replicated databases, and knows to send writes to the master and reads are distributed randomly across slaves automatically with no extra code required.

Requests will die on connection failure only if all connections fail, or the master connection fails (since master is required for write commands). However, it will continue serving from the available connections if one or more of the slaves become unavailable.

## lib/Model.php

I'll show the use of models first, since that's mainly how you'll be interfacing with the database. This class is used for extending in your apps. We'll assume the following database table for our examples:

```sql
create table mytable (
    id int not null auto_increment primary key,
    name char(48) not null,
    age int not null,
    gender enum('m','f') not null,
    index (age),
    index (gender)
);
```

Now we need to make a class for our custom model. In the `myapp` app created from [[Page routing and handler basics]], create a file called `apps/myapp/models/Mytable.php` and add the following code:

```php
<?php

class Mytable extends Model {}

?>
```

That's all that is required to define a model. We can now use it in a handler like this:

```php
<?php

// create a new object with some data
$m = new Mytable (array (
    'name' => 'John',
    'age' => 30,
    'gender' => 'm'
));

// save the data (insert or update)
$m->put ();

// output the id from the insertion
echo $m->id;

// update a value
$m->age = 31;
$m->put ();

// remove the item
$m->remove ();

?>
```

This gives us a base object with very little code that handles all our CRUD operations for us in a consistent manner. We can also do custom queries like this:

```php
<?php

$m = new Mytable ();
$res = $m->query ()
    ->where ('age > 30')
    ->where ('gender', 'm')
    ->order ('name asc')
    ->fetch (20, 0);

foreach ($res as $row) {
    // each $row is a Mytable object
    echo $row->name;
}

?>
```

If you're using this from an existing object, make sure not to forget the `query()` method at the start of the query to make sure the initial query state has been reset:

```php
<?php

$m = new Mytable ($id);

$res = $m->query ()
    ->where ('age > 30')
    ->where ('gender', 'm')
    ->order ('name asc')
    ->fetch (20, 0);

foreach ($res as $row) {
    // each $row is a Mytable object
    echo $row->name;
}

?>
```

Let's use this to extend our model with a couple custom methods:

```php
<?php

class Mytable extends Model {
    function by_age ($age) {
        $m = new Mytable ();
        return $m->query ()->where ('age', $age)->fetch ();
    }

    function by_gender ($gender) {
        $m = new Mytable ();
        return $m->query ()->where ('gender', $gender)->fetch ();
    }
}

?>
```

Now we can say things like `$res = Mytable::by_age ($age)` and `$res = Mytable::by_gender ($gender)`. Using this technique, we can encapsulate our model logic and help keep ourselves organized and our handlers short and sweet.

### Referencing other tables

The Model class gives us some convenience methods when we link two models together to mark foreign key fields. To set this up, declare your fields in your class like this:

```php
<?php

class Mytable extends Model {
    var $fields = array (
        'othertable' => array ('ref' => 'Othertable')
    );
}

?>
```

We also need a matching `Othertable` class declaration:

```php
<?php

class Othertable extends Model {}

?>
```

The `$fields` property is reserved for metadata about the fields, such as foreign key references, display names, types, etc.

Now when we refer to a `Mytable` object's `$othertable` property, it will still return the same thing as expected before, but if we call it as a method it will fetch that object for us so we can save typing by doing things like this:

```php
<?php

$myt = new Mytable ($_GET['myt_id']);
echo $myt->othertable ()->name;

?>
```

Behind the scenes, `othertable()` did an invisible `new Othertable($myt->othertable)` for us and made it possible for us to chain it in one line.

### Data validation

Models support the same data validation types as forms. You can define validation rules like this:

```php
<?php

class Mytable extends Model {
    var $verify = array (
        'email' => array (
            'email' => 1,
            'contains' => '@ourdomain.com'
        ),
        'name' => array (
            'not empty' => 1
        )
    );
}

?>
```

Alternately, you can define your validations in a separate INI-formatted file and reference it like this:

```php
<?php

class Mytable extends Model {
    var $verify = 'apps/myapp/forms/mytable.php';
}

?>
```

For more info on input validation, see [[Forms and input validation]].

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