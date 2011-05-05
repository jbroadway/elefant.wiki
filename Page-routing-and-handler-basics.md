Requests in PinkElefant are all handled by the main `index.php` file, which uses `lib/Controller.php` to determine where to send requests for handling. In this way, friendly URLs are automatic, but control of their behaviour is automatic across a whole site and not configured by individual developers. However, you can craft your app and handler names to create the URL naming conventions that you want, and the routing is flexible enough to account for most needs.

## Default handler

There is also a `default_handler` setting in `conf/config.php` that allows you to define a handler that any non-matching request falls back to. Writing a custom default handler, you can use any URL naming convention you like, adding to the built-in routing with your own rules.

The default setting of this is `admin/index`, which serves pages from the `webpage` table, or returns a 404 error if no page is found. If you write a custom default handler, make sure to handle 404 requests as well.

## Routing basics

The controller takes `$_SERVER['REQUEST_URI']` and looks for matching handlers in the following pattern:

    /{appname}/{handler} -> apps/{appname}/handlers/{handler}.php

Additional folder levels in the URL translate to sub-folders in the handlers folder. For example:

    /myapp/path/to/handler

The controller will try to map this to:

    apps/myapp/handlers/path/to/handler.php

If that's not found, it will take the last part of the URL out, add it to the `$controller->params` array (also available as `$this->params` in your handlers, more on that later), and look for a handler at the next level down:

    apps/myapp/handlers/path/to.php

If that's not found, it repeats the cycle again:

    apps/myapp/handlers/path.php

And of course, `$controller->params` now contains 2 values: `['to', 'handler']`. If this isn't found, it finally sends the request to the default handler.

But what about top-level requests?

Simple. A top-level request goes like this:

    /myapp

Becomes:

    apps/myapp/handlers/index.php

And failing that, the default handler once again takes over. Requests to `/` of course go directly to the default handler. Using this knowledge, it becomes easy to route requests to individual handlers, and to craft the URLs for our applications.

## How a handler is called

Once the right handler has been found, the `Controller::handle` method is called, which literally does the following:

```php
global $controller, $db, $conf, $page, $tpl;
ob_start ();
require ($handler);
return ob_get_clean ();
```

Line 1 makes all the usual suspects available for use in your handler without having to explicitly import them from the global namespace. Why? Because we do this all the time and I hate typing anything more than once.

We then start an output buffer, include the handler in the current context, and return the output buffer. This means anything we output via `echo` in the handler becomes part of the response of the handler.

## Writing your own handler

Let's start with a hello world and then look at a few extras from there. To save time, if you're a command-line guy like myself, you can create a new app for yourself as follows:

    cd /path/to/your/site
    php -f conf/make.php myapp

This will create a new app named `myapp` in the `apps` folder with a proper app structure, a single handler and a view. The handler, `apps/myapp/handlers/index.php`, contains:

```php
<?php $page->template = 'myapp/index'; ?>
```

But that's getting ahead of ourselves. For now, replace that with the following:

```php
<?php echo 'Hello world'; ?>
```

Now you should be able to go to `/myapp` at your site and see it display "Hello world". If you view the source, you'll notice there's a bit of extra HTML we didn't write wrapped around it. This comes from the global layout template, more on that on the [[Templates]] page.
