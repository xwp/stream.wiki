By default, Stream displays a lightweight front-end indicator to show that Stream is active and what version is being run.

It's an HTML comment that looks like this:

```html
<!-- Stream WordPress user activity plugin v2.0.0 -->
```

If you want to turn this off, there is a filter available for doing so:


```php
add_filter( 'wp_stream_frontend_indicator', function() { return false; } );
```