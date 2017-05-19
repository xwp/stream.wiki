### Do I have to connect my site in order for WP Stream to work?
Yes, WP Stream always requires a connection because it's a cloud-based service designed to keep a secure and immutable audit trail of the changes being made to your site. Think [New Relic APM](https://newrelic.com/application-monitoring) for WordPress Admin activity.

### Do I have to connect to WP Stream using my WordPress.com ID?

Yes, the only way to connect to WP Stream is via WordPress.com SSO (single sign-on). This is a security advantage that prevents WP Stream from ever needing to store user passwords. This is similar to other 3rd party sign-on methods such as login with Facebook, Twitter or Google.

WordPress.com SSO also supports [two-step authentication](http://en.support.wordpress.com/security/two-step-authentication/). This is an important feature for users who are extra-concerned about the security of their logins.

### Does WP Stream track all the front-end activity of people visiting my website?
No, WP Stream does not track any user actions performed on the front-end such as browsing pages or clicking on links.

WP Stream is designed to track changes being made to your site, which usually involves some kind of change to the MySQL database. These changes are primarily done through the WordPress Admin area, not the front-end.

The only time WP Stream would create a record for a front-end user is if they are logged in and invoking some kind of change to the database such posting a comment or creating a new post (if you have a front-end capability to do so).

### Is there a limit to the number of sites I can connect to WP Stream?
Not at all! Connect as many sites as you'd like.

### Can I store my site activity locally in the WordPress database?
No, WP Stream does not allow for records to be stored in the WordPress MySQL database.

There are several reasons for this, but generally speaking, it's not wise to store large amounts of activity logs in a content database for performance reasons and for security reasons because it prevents activity from being immutable.

The primary job of the content database should just be for serving up content to visitors as fast as possible. Bloating it with logs only creates more for it to deal with. MySQL also has performance limitations when it comes to running complex queries on large data sets.

### How is my WordPress activity sent to the WP Stream cloud?

When an action is performed in the WordPress Admin area, WP Stream makes a summary of that activity in the form of a JSON document which we call a "record". Each record is sent to our API over a secure 128-bit SSL connection.

Your records can only be saved and viewed using requests made with your unique site identifier (Site ID) and your secret token (API Key). This is why it's important to keep your API Key a secret. You can think of your Site ID as the door and your API Key as the key that unlocks it.

### Can I access my activity records over an non-secure connection?

No. All connections to our API servers require the SSL protocol. We do not allow data to be transmitted in or out of the WP Stream API over non-secure connections.

### Is there a network-wide view of all WP Stream activity on my multi-site network?

WP Stream does not currently have this capability. However, this is on the roadmap for a future release.