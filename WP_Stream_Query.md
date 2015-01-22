## Functions

You can use the `wp_stream_query()` helper function to query a custom set of records.

This function accepts one argument, an array of search parameters.

## Search Parameters

### Author
Show records associated with certain author.

 * **`author`** _(int)_ - A user ID.
 * **`author__in`** _(array)_ - An array of user IDs.
 * **`author__not_in`** _(array)_ - An array of user IDs.
 * **`author_role`** _(string)_ - A user role name (not the label).
 * **`author_role__in`** _(array)_ - An array of user role names.
 * **`author_role__not_in`** _(array)_ - An array of user role names.

**Show records for one author**

```php
$records = wp_stream_query( array( 'author' => 1 ) );
```

**Show records for multiple authors**

```php
$records = wp_stream_query( array( 'author__in' => array( 1, 2, 3 ) ) );
```

**Exclude records from certain authors**

```php
$records = wp_stream_query( array( 'author__not_in' => array( 4, 5, 6 ) ) );
```

**Show records from authors belonging to a certain role**

```php
$records = wp_stream_query( array( 'author_role' => 'editor' ) );
```

**Show records from authors belonging to certain roles**

```php
$records = wp_stream_query( array( 'author_role__in' => array( 'administrator', 'editor' ) ) );
```

**Exclude records from authors belonging to certain roles**

```php
$records = wp_stream_query( array( 'author_role__not_in' => array( 'contributor', 'subscriber' ) ) );
```

### Date

 * **`date`** _(string)_ - A date in `Y-m-d` format.
 * **`date_from`** _(string)_ - A date in `Y-m-d` format.
 * **`date_to`** _(string)_ - A date in `Y-m-d` format.
 * **`date_after`** _(string)_ - A datetime in `c` format.
 * **`date_before`** _(string)_ - A datetime in `c` format.

Read more about [Date Formatting](http://php.net/manual/en/function.date.php) in the PHP docs.

**Show records from a specific date**

```php
$records = wp_stream_query( array( 'date' => '2015-01-22' ) );
```

**Show records from a specific date range**

```php
$records = wp_stream_query( array( 'date_from' => '2015-01-01', 'date_to' => '2015-01-31' ) );
```

**Show records after a specific datetime**

```php
$records = wp_stream_query( array( 'date_after' => '2015-01-01T11:30:00+00:00' ) );
```

**Show records before a specific datetime**

```php
$records = wp_stream_query( array( 'date_before' => '2015-01-31T11:30:00+00:00' ) );
```

## IP Address
Show records associated with certain IP addresses.

 * **`ip`** _(string)_ - An IP address.
 * **`ip__in`** _(array)_ - An array of IP addresses.
 * **`ip__not_in`** _(array)_ - An array of IP addresses.

**Show records that came from an IP address**

```php
$records = wp_stream_query( array( 'ip' => '192.168.0.1' ) );
```

**Show records that came from multiple IP addresses**

```php
$records = wp_stream_query( array( 'ip__in' => array( '192.168.0.1', '127.0.0.1' ) ) );
```

**Exclude records that came from multiple IP addresses**

```php
$records = wp_stream_query( array( 'ip__not_in' => array( '192.168.0.2', '127.0.0.2' ) ) );
```

## Connector
Show records associated with certain connectors.

 * **`connector`** _(string)_ - A connectors name.
 * **`connector__in`** _(array)_ - An array of connector names.
 * **`connector__not_in`** _(array)_ - An array of connector names.

**Show records of a specific connector**

```php
$records = wp_stream_query( array( 'connector' => 'widgets' ) );
```

## Context
Show records associated with certain contexts.

 * **`context`** _(string)_ - A context name.
 * **`context__in`** _(array)_ - An array of context names.
 * **`context__not_in`** _(array)_ - An array of context names.

**Show records of a specific context**

```php
$records = wp_stream_query( array( 'context' => 'sidebar-1' ) );
```

## Action
Show records associated with certain actions.

 * **`action`** _(string)_ - An action name.
 * **`action__in`** _(array)_ - An array of action names.
 * **`action__not_in`** _(array)_ - An array of action names.

**Show records of a specific action**

```php
$records = wp_stream_query( array( 'action' => 'updated' ) );
```

### Search

 * **`search`** _(string)_ - A search word or phrase.
 * **`search_field`** _(string)_ - Which field should be searched. Defaults to `summary`.

**Show records that have these words in the summary**

```php
$records = wp_stream_query( array( 'search' => 'plugin deactivated' ) );
```

### Records

 * **`record`** _(string)_ - A record UUID.
 * **`record__in`** _(array)_ - An array or record UUIDs.
 * **`record__not_in`** _(array)_ - An array or record UUIDs.

### Pagination

 * **`records_per_page`** _(int)_ - Defaults to the `posts_per_page` setting in WordPress.
 * **`paged`** _(int)_ - Which page number to return results for. Defaults to `1`.

### Order

 * **`order`** _(string)_ - The direction in which to order the records. Defaults to `desc`.
 * **`order_by`** _(string)_ - What field to order the records by. Defaults to `date`.

### Other

 * **`meta`** _()_ - 
 * **`aggregations`** _()_ - 
 * **`fields`** _()_ - 