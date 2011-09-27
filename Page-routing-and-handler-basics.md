Requests in Elefant are all handled by the main `index.php` file, which uses `lib/Controller.php` to determine where to send requests for handling. Here is a diagram that illustrates the flow of a request through Elefant:

![Request flow in Elefant framework](http://jbroadway.github.com/elefant/diagrams/request_flow.png)

1. A new request is received by `index.php`, the front controller
2. The request is routed to the correct handler, e.g., `myapp/handler`
3. The handler determines how to handle the request, and calls on your model(s) to return the requested data
4. The handler renders the data with a view template and returns it to the front controller
5. The front controller optionally renders the final output with a layout template
6. The response is returned to the user

## Routing basics

In Elefant, friendly URLs are automatic, but control of their behaviour is automatic across a whole site and not configured by individual developers. However, you can craft your app and handler names to create the URL naming conventions that you want, and the routing is flexible enough to account for most any needs.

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

And of course, `$controller->params` now contains 2 values: `['to', 'handler']`. If this isn't found, it adds the last element to the start of `$controller->params` so that it contains `['path', 'to', 'handler']` and checks for the default handler for the app:

    apps/myapp/handlers/index.php

And failing that, finally sends the request to the default handler.

But what about top-level requests?

Simple. A top-level request goes like this:

    /myapp

Becomes:

    apps/myapp/handlers/index.php

And failing that, the default handler once again takes over. Requests to `/` of course go directly to the default handler. Using this knowledge, it becomes easy to route requests to individual handlers, and to craft the URLs for our applications.

## Default handler

There is a `default_handler` setting in `conf/config.php` that allows you to define a handler that any non-matching request falls back to. Writing a custom default handler, you can use any URL naming convention you like, adding to the built-in routing with your own rules.

The default setting of this is `admin/page`, which serves pages from the `webpage` table, or returns a 404 error if no page is found. If you write a custom default handler, make sure to handle 404 requests as well.

## How a handler is called

Once the right handler has been found, the `Controller::handle` method is called, which simply does the following:

```php
global $controller, $page, $tpl, $memcache;
ob_start ();
require ($handler);
return ob_get_clean ();
```

Line 1 makes all the usual suspects available for use in your handler without having to explicitly import them from the global namespace. This saves us typing when accessing the template rendered, page object, and the controller itself (although for that you can simply use `$this` instead).

We then start an output buffer, include the handler in the current context, and return the output buffer. This means anything we output via `echo` in the handler becomes part of the response of the handler.

## Writing your own handler

Let's start with a hello world and then look at a few extras from there. To save time, if you're a command-line guy like myself, you can create a new app for yourself as follows:

```bash
cd /path/to/your/site
php -f conf/make.php myapp
```

This will create a new app named `myapp` in the `apps` folder with a proper app structure, a single handler and a view. The handler, `apps/myapp/handlers/index.php`, contains:

```php
<?php $page->template = 'myapp/index'; ?>
```

But that's getting ahead of ourselves. For now, replace that with the following:

```php
<?php echo 'Hello world'; ?>
```

Now you should be able to go to `/myapp` at your site and see it display "Hello world". If you view the source, you'll notice there's a bit of extra HTML we didn't write wrapped around it. This comes from the global layout template, more on that on the [[Templates]] page.

### Using the extra URL components in your handler

Suppose you want to create dynamic URLs of the form /myapp/{some_id} and map these to a database table. In your handler you can get that value like this:

```php
<?php echo 'Hello ' . $this->params[0]; ?>
```

Now try going to /myapp/world or /myapp/everyone and see the output change based on the URL you use.

To turn this into a list of named parameters, you can simply add this line to the top of your handler:

```php
<?php

list ($name) = $this->params;

echo 'Hello ' . $name;

?>
```

### Specifying a view for your handler

To send your handler output through a specific view, simply set the `$page->template` to the view name like this:

```php
<?php
$page->template = 'myapp/index';
echo 'Hello ' . $this->params[0];
?>
```

Now the output of your handler will be sent to the view `apps/myapp/views/index.html`. You can also render a view within your handler and still pass the output to the main view for the handler, like this:

```php
<?php
$page->template = 'myapp/index';
echo $tpl->render ('myapp/otherview', array ('who' => $this->params[0]));
?>
```

If we create the file `apps/myapp/views/otherview.html` and add the code below, we'll get the same output as before.

```html
Hello {{ who }}
```

### Alternate layouts

Just like views, you can specify a different global template - or layout - for your handler like this:

```php
<?php
$page->layout = 'myapp';
$page->template = 'myapp/index';
echo 'Hello ' . $this->params[0];
?>
```

Now in the `layouts` folder, duplicate the `default.html` file and name it `myapp.html`. Edit as you please so you can see the change take effect.

### Using no template or layout

To use no template, but still use a layout, you can set the `$page->template` to empty (`''`). To stop the output from being sent to a template at all, view or layout, set `$page->template` to false. This is useful for things like JSON-formatted responses. For example:

```php
<?php
$page->template = false;
header ('Content-Type: application/json');
echo json_encode (array ('foo' => 'bar'));
?>
```

### Calling handlers from each other

As your application grows, you may want to combine the output of one handler with another. To do this, simply run the other handler inside the current one:

```php
<?php
echo $this->run ('myapp/otherhandler');
?>
```

Remember, we're in `Controller::handle` so we can use `$this` to refer to the controller. If you need to pass custom data to a handler, you can do so via:

```php
<?php
echo $this->run ('myapp/otherhandler', array ('foo' => 'bar'));
?>
```

This is then accessible in the other handler as `$this->data`.

A handler can check if it's being called from the web or internally with the `$this->internal` value, which is false for directly external requests, and true whenever a handler is called from within another handler or view template.

## Redirects

To redirect a request and exit the script, use the following command:

```php
<?php

$this->redirect ('/go/here');

?>
```