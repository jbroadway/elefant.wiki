You'll notice in the documentation and in the code there isn't much use of require(). That's because PinkElefant uses autoloading for anything in its core `lib` folder as well as anything in `apps/*/models` and `apps/*/lib`. Just make sure your class and file names match and it will be included automatically upon first reference.

In this way, you can create a custom model in `apps/myapp/models/Mytable.php` then refer to it immediately in any handler just by:

```php
<?php

$obj = new Mytable ($_GET['id']);

?>
```

## Naming conflicts

PinkElefant does not use PHP's namespaces at this time. A good idea is to name your classes with your app name as a prefix, or use namespaces in your custom code if you feel the need to.

&lt;rant>
To be honest, I've programmed in PHP for over 12 years and built huge applications in it. I've integrated lots of different applications and libraries, and rarely ran into naming conflicts that couldn't be solved by prefixing or renaming a class as we went. PHP's namespaces implementation is both ugly and confusing for less advanced users compared to other languages. PHP can be awkward enough already, and the philosophy behind PinkElefant is to play on its strengths, one of which is its simplicity. So please use namespaces if they suit you, but that's the rationale why they're not in the core framework.
&lt;/rant>

For the sake of completeness, here are the classes that will cause potential naming conflicts (since I did keep these pretty universal):

* Controller
* Form
* Model
* Page
* Template
* User
* Webpage

Just don't use those, and you should be fine.