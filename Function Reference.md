## wp_stream_filter_input

Gets a specific external variable by name and optionally filters it.

This is a polyfill function intended to be used in place of PHP's native `filter_input()` function, which can occasionally be unreliable. See issue [#257](https://github.com/wp-stream/stream/issues/257) for more info.

```php
wp_stream_filter_input( $type, $variable_name, $filter = null, $options = array() );
```

**Return:** Value of the requested variable on success, `false` if the filter fails, or `null` if the `$variable_name` is not set.

**Since:** [1.2.5](https://github.com/wp-stream/stream/releases/tag/1.2.5)

**Source file:** includes/functions.php

### Params

**`$type` (int)** - One of `INPUT_GET`, `INPUT_POST`, `INPUT_COOKIE`, `INPUT_SERVER`, or `INPUT_ENV`.

**`$variable_name` (string)** - Name of a variable to get.

**`$filter` (int)** - The ID of the filter to apply. The [Types of filters](http://php.net/manual/en/filter.filters.php) manual page lists the available filters.

**`$options` (mixed)** - Associative array of options or bitwise disjunction of flags. If filter accepts options, flags can be provided in "flags" field of array.