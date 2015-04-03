## Description

Since version `2.0.3` there is a custom [WP-CLI](http://wp-cli.org/commands/) command available for querying records via the command line.

The `query` subcommand can accept any available [query parameter](https://github.com/wp-stream/stream/wiki/Query-Reference#query-parameters) as an argument.

## Basic Usage

```bash
$ wp stream query
$ wp stream query --author=1
$ wp stream query --author_role__not_in=administrator --date_after=2015-01-01T12:00:00
$ wp stream query --author=1 --action=login --records_per_page=50 --fields=created --order=asc
```

## Fields

If the `fields` argument is undefined the default output will be:

 * **`created`**
 * **`ip`**
 * **`author`**
 * **`author_meta.user_login`**
 * **`author_role`**
 * **`summary`**

Notice that you can get specific fields from within an object field by using a `.` (dot).

You can override the default `fields` output by adding additional options to the [`wp-cli.yml`](http://wp-cli.org/config/) configuration file in your project:

```yaml
stream query:
    fields: created,summary,author_meta.user_login
```

## Format

There is also a reserved `format` argument available to change the output of the query results.

 * **`table`** _(default)_ - Displays results in ASCII table format
 * **`count`** - Displays only the number of results found
 * **`json`** - Displays results in raw JSON format
 * **`json_pretty`** - Displays results in a readable JSON format with whitespace
 * **`csv`** - Displays results in CSV format

**Examples:**

```bash
$ wp stream query --format=count
$ wp stream query --author=1 --format=json
```