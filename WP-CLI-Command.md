Since version `2.0.3` there is a custom [WP-CLI](http://wp-cli.org/commands/) command available for querying records via the command line.

The `query` subcommand can accept any available [query parameter](https://github.com/wp-stream/stream/wiki/Query-Reference#query-parameters) as an argument.

**Examples:**

```
$ wp stream query
$ wp stream query --author=1
$ wp stream query --author_role__not_in=administrator --date_after=2015-01-01T12:00:00
$ wp stream query --author=1 --action=login --records_per_page=50 --fields=created --order=asc
```