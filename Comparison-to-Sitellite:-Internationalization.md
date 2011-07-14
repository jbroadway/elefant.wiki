Back to [[Comparison to Sitellite CMS]].

***

Elefant borrows its main ideas here from Sitellite as well, but renames them. In Sitellite, to translate a string, you would use:

```
<?php

echo intl_get ('My string');

?>
```

In Elefant, you would say:

```
<?php

echo i18n_get ('My string');

?>
```

`intl_getf()` also becomes `i18n_getf()`.

## Template strings

In Sitellite templates, you would translate text like this:

```
{intl My string}
```

In Elefant, this becomes:

```
{"My string"}
```

## Translation files

Elefant supports the same translation file formats as Sitellite, in a `lang` folder instead of `inc/lang`, as well as the same ability to set default languages, fallbacks, and negotiation methods. For more info, see [[Internationalization]].