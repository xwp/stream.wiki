## Args

## Author
Show records associated with certain author.

 * **`author`** _(int)_ - A user ID
 * **`author__in`** _(array)_ - An array of user IDs
 * **`author__not_in`** _(array)_ - An array of user IDs
 * **`author_role`** _(string)_ - A user role name (not the label)
 * **`author_role__in`** _(array)_ - An array of user role names
 * **`author_role__not_in`** _(array)_ - An array of user role names

**Show records for one author**

```php
$query = wp_stream_query( array( 'author' = 1 ) );
```

**Show records for multiple authors**

```php
$query = wp_stream_query( array( 'author__in' = array( 1, 2, 3 ) ) );
```

**Exclude records from certain authors**

```php
$query = wp_stream_query( array( 'author__not_in' = array( 4, 5, 6 ) ) );
```

**Show records from authors belonging to a certain role**

```php
$query = wp_stream_query( array( 'author_role' = 'editor' ) );
```

**Show records from authors belonging to certain roles**

```php
$query = wp_stream_query( array( 'author_role__in' = array( 'administrator', 'editor' ) ) );
```

**Exclude records from authors belonging to certain roles**

```php
$query = wp_stream_query( array( 'author_role__not_in' = array( 'contributor', 'subscriber' ) ) );
```

### Search

search
search_field

### Date

 * date
 * date_from
 * date_to
 * date_after
 * date_before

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