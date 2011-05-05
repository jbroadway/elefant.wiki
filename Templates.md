Templates are used for two things, views and layouts. A view is the output for a particular handler. A layout then provides the overall style for multiple handlers, the _design_ of your site. Views live in the `views` folder inside your apps. Layouts are stored in the global `layouts` folder.

Templates use a style of tagging inspired by Django's template engine. It then compiles templates to PHP code and caches the PHP files in the global `cache` folder. Any time the HTML template is modified, it will see the changed file modification time and re-generate the PHP automatically. This means templates benefit from opcode caching and other performance benefits of pure PHP, but we get to use a simplified tag syntax.

## Variables
