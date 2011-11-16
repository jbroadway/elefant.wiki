Adding locking to prevent editing conflicts is easy in Elefant. Here is the usage pattern:

```php
<?php

// Let's look for a lock on the 'about-us' page
$lock = new Lock ('Webpage', 'about-us');

if ($lock->exists ()) {
    // Editing is locked by another user
    $page->title = i18n_get ('Editing Locked');
    echo $tpl->render ('admin/locked', $lock->info ());
    return;
} else {
    // It's not locked, so let's lock it for ourselves
    $lock->add ();
}

// Proceed with our edits...

// When we want to remove the lock after saving our changes, we simply add this:
$lock->remove ();

?>
```