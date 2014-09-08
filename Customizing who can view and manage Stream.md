Stream has two access capabilities, _viewing_ Stream and _managing_ Stream. These capabilities are defined in the Stream codebase [here](https://github.com/wp-stream/stream/blob/1a32d57837011dfec73df634960c4260fd649143/includes/admin.php#L31-L32).

###Viewing Stream

Viewing records requires the `view_stream` capability to be assigned to a role.

Assigning a capability to a user role can be done on the Stream Settings screen in the WP Admin under **Role Access**. Every role that is selected here is given the `view_stream` capability.

![Stream Settings > Role Access](http://note.io/1xyWW1b)

Alternatively, you can assign capabilities to user roles programmatically using the [`add_cap()`](http://codex.wordpress.org/Function_Reference/add_cap) function in WordPress core.

###Managing Stream

Stream Settings on the other hand can be changed by any role that has been granted the `manage_options` capability. This is a high-level generic capability that is built into WordPress core and reserved for Administrators to be able to change settings. It is used most commonly by other plugins for the same purpose.

**Note: If you can _manage_ Stream, it also means you can _view_ Stream.**

If you would like certain roles to not be able to change Stream Settings, then the `manage_options` capability should be removed from their role. In general, it is best practice not to block Administrators from anything. This is why Stream is manageable by Administrators by default.

If you would like certain _users_ to not be able to change Stream Settings, then you can do this:

```php
/**
 * Hide Stream from a specific list of users.
 *
 * @filter wp_stream_disable_admin_access
 *
 * @return bool
 */
function my_site_hide_stream_from_users() {
	// A list of usernames you want to block from accessing Stream
	$usernames = array(
		'frankiejarrett',
		'lukecarbis',
		'shadysharaf',
	);

	$current_user = wp_get_current_user();

	if (
		isset( $current_user->user_login )
		&&
		in_array( $current_user->user_login, $usernames )
	) {
		return true;
	}

	return false;
}
add_filter( 'wp_stream_disable_admin_access', 'my_site_hide_stream_from_users' );
```