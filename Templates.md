Templates are used for two things, views and layouts. A view is the output for a particular handler. A layout then provides the overall style for multiple handlers, the _design_ of your site. Views live in the `views` folder inside your apps. Layouts are stored in the global `layouts` folder.

Templates use a style of tagging inspired by Django's template engine. It then compiles templates to PHP code and caches the PHP files in the global `cache` folder. Any time the HTML template is modified, it will see the changed file modification time and re-generate the PHP automatically. This means templates benefit from opcode caching and other performance benefits of pure PHP, but we get to use a simplified tag syntax.

## Variables

Tags in templates take the form `{{tag}}` or `{{ tag }}` (spaces are optional). These are substituted with a variable of one the following forms:

Variables passed to `Template::render`:

    {{ body }} -> $data->body

Global objects:

    {{ user.name }} -> $GLOBALS['user']->name

Super-globals:

    {{ $_POST.value }} -> $_POST['value']

Constant or static method from a class:

    {{ User::is_valid() }} -> User::is_valid()

Functions:

    {{ db_shift('select * from foo') }}

As you can see, it accepts a wide range of values, making for a flexible template language while still maintaining simplicity.

## Filters

By default, all variable output goes through `htmlspecialchars()` to prevent XSS attacks. There is flexible validation of input data, escaping of database input to prevent injection, but to be thorough we filter on the way out too.

### Disabling `htmlspecialchars()`

To output a value with no filtering, use:

    {{ value|none }}

That's the basic format for all filters, however `none` is a special filter that simply disables all output filtering for that value.

### Custom filters

You can specify any function, built-in or custom, as an output filter. For example:

    {{ title|strtoupper }} -> strtoupper ($data->body)

You can also pass parameters to a filter like this:

    {{ timestamp|date ('F j', %s) }} -> date ('F j', $data->timestamp)

A more complex (or convoluted?) example:

    {{ id|db_shift ('select title from foo where id = ?', %s) }}
    -> db_shift ('select title from foo where id = ?', $data->id)

This is obviously messy, so you can always create wrapper functions to keep SQL and other untidiness out of your templates.

### Filter chains

You can specify a series of filters to be applied to a value. Just add more filters after the first:

    {{ value|filter1|filter2 }} -> filter2 (filter1 ($data->value))

For example:

    {{ timestamp|date ('F j', %s)|strtoupper }} -> strtoupper (date ('F j', $data->value))

## Conditions

