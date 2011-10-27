You'll notice in the documentation and in the code there isn't much use of require(). That's because Elefant uses autoloading for anything in its core `lib` folder as well as anything in `apps/*/models` and `apps/*/lib`. Just make sure your class and file names match and it will be included automatically upon first reference.

In this way, you can create a custom model in `apps/myapp/models/Mytable.php` then refer to it immediately in any handler just by:

```php
<?php

$obj = new Mytable ($_GET['id']);

?>
```

### PSR-0 Autoloading

For compatibility with other general-purpose frameworks, Elefant's autoloading falls back to the PSR-0 specification. To use any PSR-0 compatible framework, simply drop it into `lib/vendors/` and use it as expected.

## Namespaces

Elefant does not use PHP's namespaces for its own classes, however it does play nice if you use them in yours. Here's an example use of namespaces in your custom code that takes advantage of the autoloading:

```php
<?php // apps/test/lib/Form.php

namespace test;

class Form {
    var $name = 'default';
}

?>
```

In the above example, I created a class with a clear naming conflict with one of the core classes (had we not put it in its own namespace). Next, let's look at a handler that uses both our custom `Form` class and the core `Form` class in the same script:

```php
<?php // apps/test/handlers/index.php

// To use our new form, we simply instantiate.
// The autoloader will know to look in our app
// based on the namespace.
$form = new test\Form;

// Now let's alias the core Form object and use that too.
use Form as CoreForm;
$cform = new CoreForm;

?>
```

To save typing, you can also alias `test\Form` as well:

```php
<?php

use Form as CoreForm;
use test\Form as Form;

$form = new Form; // alias of test\Form class
$cform = new CoreForm; // alias of core Form class

?>
```

Here is the full list of classes defined by the Elefant core:

* ActiveResource
* Cache
* Controller
* Debugger
* Form
* I18n
* MemcacheExt
* Model
* MongoManager
* MongoModel
* Page
* Template
* User
* Webpage

I've kept these in the global namespace to save typing and keep things simple. Since there are numerous functions in the core as well, and you can't simply say `from foo import *` but rather have to type the namespace prefix before them every time anyway, namespaces quickly become cumbersome for these. The above example shows how you can avoid conflicts, and how Elefant plays nicely with other PHP libraries whether they use namespaces or not.