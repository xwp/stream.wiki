## Description

`WP_Stream_Query` is a class defined in `classes/class-wp-stream-query.php` and in many ways is similar to [`WP_Query`](http://codex.wordpress.org/Class_Reference/WP_Query) except it deals only with fetching activity records from WP Stream, not WordPress content.

### Return

The Stream query will return an `array` of record `objects`.

Each record `object` contains these fields:

 * **`type`**
 * **`site_id`**
 * **`blog_id`**
 * **`object_id`**
 * **`author`**
 * **`author_role`**
 * **`visibility`**
 * **`ip`**
 * **`created`**
 * **`summary`**
 * **``**
 * **``**
 * **``**
 * **``**
 * **``**
 * **``**

### Usage

You can use the `wp_stream_query()` helper function to query a custom set of records. This function accepts one argument, an array of query parameters.

This function will return an _array_ of record _objects_.

Once you have queried a set of results

**Example:**

```php
$args = array(
	'records_per_page' => 50,
	'author'           => 1,
	
);
$records = wp_stream_query( $args );

foreach ( $records as $record ) {
	echo $record->summary . '<br>';
}
```

## Query Parameters

### Author
Get records associated with certain authors.

 * **`author`** _(int)_ - A user ID.
 * **`author__in`** _(array)_ - An array of user IDs.
 * **`author__not_in`** _(array)_ - An array of user IDs.
 * **`author_role`** _(string)_ - A user role name (not the label).
 * **`author_role__in`** _(array)_ - An array of user role names.
 * **`author_role__not_in`** _(array)_ - An array of user role names.

**Get records for one author**

```php
$records = wp_stream_query( array( 'author' => 1 ) );
```

**Get records for multiple authors**

```php
$records = wp_stream_query( array( 'author__in' => array( 1, 2, 3 ) ) );
```

**Get records excluding certain authors**

```php
$records = wp_stream_query( array( 'author__not_in' => array( 4, 5, 6 ) ) );
```

**Get records from authors belonging to a certain role**

```php
$records = wp_stream_query( array( 'author_role' => 'editor' ) );
```

**Get records from authors belonging to certain roles**

```php
$records = wp_stream_query( array( 'author_role__in' => array( 'administrator', 'editor' ) ) );
```

**Get records from authors not belonging to certain roles**

```php
$records = wp_stream_query( array( 'author_role__not_in' => array( 'contributor', 'subscriber' ) ) );
```

### Date

 * **`date`** _(string)_ - A datetime string in `Y-m-d` format.
 * **`date_from`** _(string)_ - A datetime string in `Y-m-d` format.
 * **`date_to`** _(string)_ - A datetime string in `Y-m-d` format.
 * **`date_after`** _(string)_ - A datetime string in `Y-m-d` or `c` formats.
 * **`date_before`** _(string)_ - A datetime string in `Y-m-d` or `c` formats.

Read more about [Date Formatting](http://php.net/manual/en/function.date.php) in the PHP docs.

**Get records from a specific date**

```php
$records = wp_stream_query( array( 'date' => '2015-01-22' ) );
```

**Get records from a specific date range**

```php
$records = wp_stream_query( array( 'date_from' => '2015-01-01', 'date_to' => '2015-01-31' ) );
```

**Get records after a specific datetime**

```php
$records = wp_stream_query( array( 'date_after' => '2015-01-01T19:30:00+00:00' ) );
```

**Get records before a specific date**

```php
$records = wp_stream_query( array( 'date_before' => '2015-01-31' ) );
```

## IP Address
Get records associated with certain IP addresses.

 * **`ip`** _(string)_ - An IP address.
 * **`ip__in`** _(array)_ - An array of IP addresses.
 * **`ip__not_in`** _(array)_ - An array of IP addresses.

**Get records that came from an IP address**

```php
$records = wp_stream_query( array( 'ip' => '192.168.0.1' ) );
```

**Get records that came from certain IP addresses**

```php
$records = wp_stream_query( array( 'ip__in' => array( '192.168.0.1', '127.0.0.1' ) ) );
```

**Get records that did not come from certain IP addresses**

```php
$records = wp_stream_query( array( 'ip__not_in' => array( '192.168.0.2', '127.0.0.2' ) ) );
```

## Connector
Get records associated with certain connectors.

 * **`connector`** _(string)_ - A connectors name.
 * **`connector__in`** _(array)_ - An array of connector names.
 * **`connector__not_in`** _(array)_ - An array of connector names.

**Get records of a specific connector**

```php
$records = wp_stream_query( array( 'connector' => 'widgets' ) );
```

## Context
Get records associated with certain contexts.

 * **`context`** _(string)_ - A context name.
 * **`context__in`** _(array)_ - An array of context names.
 * **`context__not_in`** _(array)_ - An array of context names.

**Get records of a specific context**

```php
$records = wp_stream_query( array( 'context' => 'sidebar-1' ) );
```

## Action
Get records associated with certain actions.

 * **`action`** _(string)_ - An action name.
 * **`action__in`** _(array)_ - An array of action names.
 * **`action__not_in`** _(array)_ - An array of action names.

**Get records of a specific action**

```php
$records = wp_stream_query( array( 'action' => 'updated' ) );
```

### Search

 * **`search`** _(string)_ - A search word or phrase.
 * **`search_field`** _(string)_ - Which field should be searched. Defaults to `summary`.

**Get records that have these words in the summary**

```php
$records = wp_stream_query( array( 'search' => 'plugin deactivated' ) );
```

### Records

 * **`record`** _(string)_ - A record UUID.
 * **`record__in`** _(array)_ - An array or record UUIDs.
 * **`record__not_in`** _(array)_ - An array or record UUIDs.

### Pagination

 * **`records_per_page`** _(int)_ - The number of records to display on each page. Defaults to the `posts_per_page` setting in WordPress.
 * **`paged`** _(int)_ - Which page number to show results for. Defaults to `1`.

### Order

 * **`order`** _(string)_ - The direction in which to order the records. Defaults to `desc`.
 * **`order_by`** _(string)_ - What field to order the records by. Defaults to `date`.