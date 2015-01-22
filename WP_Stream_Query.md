## Args

## Author
Show records associated with certain author.

 * **`author`** _(int)_ - A user ID.
 * **`author__in`** _(array)_ - An array of user IDs.
 * **`author__not_in`** _(array)_ - An array of user IDs.
 * **`author_role`** _(string)_ - A user role name (not the label).
 * **`author_role__in`** _(array)_ - An array of user role names.
 * **`author_role__not_in`** _(array)_ - An array of user role names.

**Show records for one author**

```php
$query = wp_stream_query( array( 'author' => 1 ) );
```

**Show records for multiple authors**

```php
$query = wp_stream_query( array( 'author__in' => array( 1, 2, 3 ) ) );
```

**Exclude records from certain authors**

```php
$query = wp_stream_query( array( 'author__not_in' => array( 4, 5, 6 ) ) );
```

**Show records from authors belonging to a certain role**

```php
$query = wp_stream_query( array( 'author_role' => 'editor' ) );
```

**Show records from authors belonging to certain roles**

```php
$query = wp_stream_query( array( 'author_role__in' => array( 'administrator', 'editor' ) ) );
```

**Exclude records from authors belonging to certain roles**

```php
$query = wp_stream_query( array( 'author_role__not_in' => array( 'contributor', 'subscriber' ) ) );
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
$query = wp_stream_query( array( 'date' => '2015-01-22' ) );
```

**Show records from a specific date range**

```php
$query = wp_stream_query( array( 'date_from' => '2015-01-01', 'date_to' => '2015-01-31' ) );
```

**Show records after a specific datetime**

```php
$query = wp_stream_query( array( 'date_after' => '2015-01-01T11:30:00+00:00' ) );
```

**Show records before a specific datetime**

```php
$query = wp_stream_query( array( 'date_before' => '2015-01-31T11:30:00+00:00' ) );
```

### Search

 * **`search`** _(string)_ - A search word or phrase.
 * **`search_field`** _(string)_ - Which field should be searched. Defaults to `summary`.

**Show records that have these words in the summary**

```php
$query = wp_stream_query( array( 'search' => 'awesome sauce' ) );
```

### Records

 * record
 * record__in
 * record__not_in

### Pagination

 * records_per_page
 * paged

### Order

 * order
 * order_by

### Other

 * meta
 * aggregations
 * fields