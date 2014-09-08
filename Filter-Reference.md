### `wp_stream_check_connector_is_excluded`

Allows excluded connectors to be overridden and registered.

```php
apply_filters( 'wp_stream_check_connector_is_excluded', $is_excluded, $connector, $excluded_connectors );
```

**Return:** (bool) True if excluded, otherwise false.

**Since:** [1.3.0](https://github.com/wp-stream/stream/releases/tag/1.3.0)

**Source file:** classes/class-wp-stream-connectors.php

#### Params

**`$connector` (string)** - The current connector's slug.

**`$excluded_connectors` (array)** - An array of all excluded connector slugs.


***


### `wp_stream_connectors`

Allows for adding additional connectors via classes that extend `WP_Stream_Connector`.

```php
apply_filters( 'wp_stream_connectors', $classes );
```

**Return:** (array) An array of connector class names.

**Since:** [0.2.0](https://github.com/wp-stream/stream/releases/tag/0.2)

**Source file:** classes/class-wp-stream-connectors.php


***


### `wp_stream_disable_admin_access`

Manually disable Stream from the WP Admin for certain cases, such as, [blocking specific users](https://github.com/wp-stream/stream/wiki/Customizing-who-can-view-and-manage-Stream#managing-stream).

```php
apply_filters( 'wp_stream_disable_admin_access', false );
```

**Return:** (bool) True if disabled, otherwise false.

**Since:** [1.4.0](https://github.com/wp-stream/stream/releases/tag/1.4.0)

**Source file:** classes/class-wp-stream-admin.php


***


### `wp_stream_record_array`

Allows modification of record information just before logging occurs.

```php
apply_filters( 'wp_stream_record_array', $records );
```

**Return:** (array) An array of record data.

**Since:** [0.2.0](https://github.com/wp-stream/stream/releases/tag/0.2)

**Source file:** classes/class-wp-stream-db.php