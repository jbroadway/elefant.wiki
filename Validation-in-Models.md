Elefant models can include validation rules that work using `Form::verify_values()`. Simply add them in one of two ways:

```php
<?php

class MyTable extends Model {
	var $verify = array (
		'email' => array (
			'email' => 1,
			'contains' => '@domain.com'
		),
		'name' => array (
			'not empty' => 1
		)
	);
}

?>
```

Alternately, you can include them from an INI file like you can with forms:

```php
<?php

class MyTable extends Model {
	var $verify = 'apps/myapp/forms/mytable.php';
}

?>
```

For more info about validation rules, see [[Forms and input validation]].