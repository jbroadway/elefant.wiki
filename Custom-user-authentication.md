In addition to the built-in user app and its `User` Model object, Elefant supports custom authentication schemes through a function called `simple_auth()` defined in `lib/Functions.php`.

By default, the function implements the HTTP Basic authentication scheme, but it can be extended to support a variety of authentication mechanisms.

As the name implies, `simple_auth()` implements a simple authentication mechanism based on callbacks. You provide two functions:

### verifier(user, pass) -> bool

This function takes a username/password combo and checks if it's valid. Where it determines that info is completely up to you.

### method(callback) -> bool

This function takes the verifier function as a callback. Its job is to provide the method or protocol support.

In HTTP Basic, that means checking for the `$_SERVER['PHP_AUTH_USER']` and `$_SERVER['PHP_AUTH_PW']` values, passing them to the verifier, and on failure returning the necessary HTTP headers.

In the case of cookie-based authentication, it initializes the session, passes the username/password values from `$_POST` to the verifier if those are set, and if not then it verifies the session cookie if present.

`simple_auth()` takes these functions and combines them like this:

    return call_user_func ($method, $verifier);

How you call the verifier from your method function is up to you.

You can see the HTTP Basic support in the function itself in `lib/Functions.php`. Implementing it on our own would look like this:

```php
<?php

function http_basic_method ($callback) {
    if (! isset ($_SERVER['PHP_AUTH_USER']) || ! call_user_func ($callback, $_SERVER['PHP_AUTH_USER'], $_SERVER['PHP_AUTH_PW'])) {
        header ('WWW-Authenticate: Basic realm="This Website"');
        header ('HTTP/1.0 401 Unauthorized');
        return false;
    }
    return true;
}

function global_verifier ($user, $pass) {
    global $conf;
    if ($user == $conf['General']['master_username'] && $pass == $conf['General']['master_password']) {
        return true;
    }
    return false;
}

if (! simple_auth ('global_verifier', 'http_basic_method')) {
    // not logged in
    echo 'You must be logged in to access these pages.';
    return;
}

// good to go!

?>
```

For a more complex example, see `apps/admin/models/User.php` which implements the cookie-based authentication against the user database table. It wraps the `simple_auth()` call in `User::require_login` for convenience, but the implementation is exactly the same otherwise.

As you can see, implementing your own authentication scheme using this technique is pretty straightforward and easy.