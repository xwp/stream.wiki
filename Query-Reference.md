## Description

`WP_Stream_Query` is a class defined in [`classes/class-wp-stream-query.php`](https://github.com/wp-stream/stream/blob/master/classes/class-wp-stream-query.php) and in many ways is similar to [`WP_Query`](http://codex.wordpress.org/Class_Reference/WP_Query) except it deals only with fetching activity records from WP Stream, not WordPress content.

## Usage

### Return Values

The Stream query will return an `array` of record `objects`.

Each record `object` contains these fields:

 * **`ID`** _(string)_ - The record UUID.
 * **`created`** _(string)_ - The datetime string of when the record was created.
 * **`site_id`** _(int)_ - The network site ID.
 * **`blog_id`** _(int)_ - The blog ID on the network.
 * **`object_id`** _(int)_ - ID of the object the record pertains to.
 * **`author`** _(int)_ - The user ID of the record author.
 * **`author_role`** _(string)_ - The user role of the record author.
 * **`summary`** _(string)_ - A summary of the record activity.
 * **`connector`** _(string)_ - The connector associated with the record.
 * **`context`** _(string)_ - The context associated with the record.
 * **`action`** _(string)_ - The action associated with the record.
 * **`ip`** _(string)_ - The IP address of the record author.
 * **`author_meta`** _(object)_ - An object of strings containing additional author fields.
 * **`stream_meta`** _(object)_ - An object of strings containing additional record fields.

### Loop

You can use the `wp_stream_query()` helper function to query a custom set of records. This function accepts one argument, an `array` of [query parameters](https://github.com/wp-stream/stream/wiki/Query-Reference#query-parameters).

After you have queried a set of results, you can access the data of each record using a basic `foreach` loop.

**Example:**

```php
$args = array(
	'records_per_page' => 50,
	'author'           => 1,
	'date_after'       => '2015-01-01',
);
$records = wp_stream_query( $args );

foreach ( $records as $record ) {
	echo $record->summary . '<br>';
}
```

The above example will get the last 50 records that authored by user ID `1` after January 1st, 2015 and print each summary on a new line.

### WP-CLI Command

Since version `2.0.3` there is a custom [WP-CLI](http://wp-cli.org/commands/) command available for querying records via the command line.

The `query` subcommand can accept any available [query parameter](https://github.com/wp-stream/stream/wiki/Query-Reference#query-parameters) as an argument.

**Examples:**

```
$ wp stream query
$ wp stream query --author=1
$ wp stream query --author_role__not_in=administrator --date_after=2015-01-01T12:00:00
$ wp stream query --author=1 --action=login --records_per_page=50 --fields=created --order=asc
```

If the `fields` argument is not provided the default output will be:

 * **`created`**
 * **`ip`**
 * **`author`**
 * **`author_meta.user_login`**
 * **`author_role`**
 * **`summary`**

Notice that you can get specific fields from within an object field by using a `.` (dot).

## Query Parameters

### Author
Get records associated with certain authors.

 * **`author`** _(int)_ - A user ID.
 * **`author__in`** _(array)_ - An array of user IDs.
 * **`author__not_in`** _(array)_ - An array of user IDs.
 * **`author_role`** _(string)_ - A user role name (**not** the label).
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

**Get records of multiple connectors**

```php
$records = wp_stream_query( array( 'connector__in' => array( 'widgets', 'posts', 'users' ) ) );
```

**Get records not of certain connectors**

```php
$records = wp_stream_query( array( 'connector__not_in' => array( 'menus', 'installer' ) ) );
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

**Get records of multiple contexts**

```php
$records = wp_stream_query( array( 'context__in' => array( 'plugins', 'sessions', 'post' ) ) );
```

**Get records not of certain contexts**

```php
$records = wp_stream_query( array( 'context__not_in' => array( 'page', 'themes' ) ) );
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

**Get records of multiple actions**

```php
$records = wp_stream_query( array( 'action__in' => array( 'created', 'trashed', 'deactivated' ) ) );
```

**Get records not of certain actions**

```php
$records = wp_stream_query( array( 'action__not_in' => array( 'login', 'logout', 'sorted' ) ) );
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

**Get the latest 25 records**

```php
$records = wp_stream_query( array( 'records_per_page' => 25 ) );
```

### Order

 * **`order`** _(string)_ - The direction in which to order the records. Defaults to `desc`.
 * **`orderby`** _(string)_ - What field to order the records by. Defaults to `date`.

**Get the latest records ordered by connector**

```php
$records = wp_stream_query( array( 'orderby' => 'connector', 'order' => 'asc' ) );
```

**Get the latest records ordered by author role**

```php
$records = wp_stream_query( array( 'orderby' => 'author_role', 'order' => 'asc' ) );
```

### Fields

 * **`fields`** _(array)_ - An array of field names.

Use the fields parameter to return only the portions of the record that you are interested in. All other fields will not be included in the results.

This can improve the performance of your query and page load time when you only need a few pieces of data from a record and not the entire record itself.

It's also important to note that these fields will appear in the record object in the same order that you place them in the query.

**Get the created date of the latest records**

```php
$records = wp_stream_query( array( 'fields' => array( 'created' ) ) );
```

**Get the summary, created date and author ID of the latest 25 records**

```php
$records = wp_stream_query( array( 'records_per_page' => 25, 'fields' => array( 'summary', 'created', 'author' ) ) );
```