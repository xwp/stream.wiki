As you may noticed the `wp_stream_wp_cli_default_fields` filter is [removed](https://github.com/szepeviktor/stream/commit/93201c9ee169ab329808847fdd33fbf9e3fefcf4).
This is an example how to set your default fields in wp-cli way.

Put this in your [wp-cli.yml](http://wp-cli.org/config/)

```yaml
stream query:
    fields: created,ip,author,author_meta.user_login,author_role,summary
```

See `wp help stream query` or the [class' doc-block](https://github.com/wp-stream/stream/blob/develop/includes/wp-cli.php) for complete usage.