By default, Stream displays a lightweight front-end indicator to show that Stream is active and what version is being run.

If you want to turn this off, you can use the following code:


```php
add_filter( 'wp_stream_frontend_indicator', function() { return false; } );
```