## wp_stream_admin_menu_screens

Fires just before the Stream list table is registered.

```php
do_action( 'wp_stream_admin_menu_screens' );
```

**Return:** void

**Since:** [1.4.0](https://github.com/wp-stream/stream/releases/tag/1.4.0)

**Source file:** classes/class-wp-stream-admin.php


***


## wp_stream_after_connectors_registration

Fires after all connectors have been registered.

```php
do_action( 'wp_stream_after_connectors_registration', $connectors );
```

**Return:** void

**Since:** [1.3.0](https://github.com/wp-stream/stream/releases/tag/1.3.0)

**Source file:** classes/class-wp-stream-connectors.php

### Params

**`$connectors` (array)** - An array of connector slug/label pairs.


***


## wp_stream_after_list_table

Fires after the list table is displayed.

```php
do_action( 'wp_stream_after_list_table' );
```

**Return:** void

**Since:** [1.0.0](https://github.com/wp-stream/stream/releases/tag/1.0)

**Source file:** classes/class-wp-stream-list-table.php


***


## wp_stream_insert_column_default-{$column_title}

Allows for the addition of content under a specified column.

```php
do_action( "wp_stream_insert_column_default-{$column_title}", $item );
```

**Return:** void

**Since:** [1.0.0](https://github.com/wp-stream/stream/releases/tag/1.0)

**Source file:** classes/class-wp-stream-list-table.php

### Params

**`$item` (object)** - Contents of the row