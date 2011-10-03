Back to [[Comparison to Sitellite CMS]].

***

Elefant borrows its core database functions directly from Sitellite, but doesn't include them all. It also doesn't use a class-based approach with function wrappers as Sitellite does, but instead opts for a completely function-based approach (using PDO behind-the-scenes). The functions Elefant supports are:

* `db_error()` - Return the last error message
* `db_execute()` - Execute and return boolean
* `db_fetch_array()` - Fetch an array of objects
* `db_lastid()` - Fetch the last inserted id
* `db_pairs()` - Fetch an associative array of two fields
* `db_shift()` - Fetch a single field from the first result
* `db_shift_array()` - Fetch an array of a single field
* `db_single()` - Fetch a single object

The PDO connections are stored in a global `$db_list` array. You can fetch a connection object via `db_get_conn()`.

From here, the two diverge. Sitellite uses its collections with lots of introspection and layers, and Elefant opts for a very stripped down `Model` class (see [[Database API and models]]).