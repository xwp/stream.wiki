# Core Connectors

These connectors track WordPress core actions.

## Blogs

_Requires multisite installation._

**Since:** [1.4.0](https://github.com/wp-stream/stream/releases/tag/1.4.0)

**Contexts**
* {Blog Name}

**Actions**
* Updated
* Created
* Archived
* Deleted

## Comments

**Since:** [0.9.0](https://github.com/wp-stream/stream/releases/tag/0.9)

**Contexts**
* Comments
* {Post Type Name}

**Actions**
* Created
* Edited
* Replied
* Approved
* Unapproved
* Trashed
* Restored
* Marked as Spam
* Unmarked as Spam
* Deleted
* Duplicate
* Throttled

## Editor

**Since:** [1.3.1](https://github.com/wp-stream/stream/releases/tag/1.3.1)

**Contexts**
* Themes
* Plugins

**Actions**
* Updated

## Installer

**Since:** [0.2.0](https://github.com/wp-stream/stream/releases/tag/0.2)

**Contexts**
* Themes
* Plugins
* WordPress

**Actions**
* Installed
* Activated
* Deactivated
* Deleted
* Updated

## Media

**Since:** [0.2.0](https://github.com/wp-stream/stream/releases/tag/0.2)

**Contexts**

Based on extension types used by `wp_ext2type()` found in [wp-includes/functions.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/functions.php).

* Image
* Audio
* Video
* Document
* Spreadsheet
* Interactive
* Text
* Archive
* Code

**Actions**
* Attached
* Uploaded
* Updated
* Deleted
* Assigned
* Unassigned

## Menus

**Since:** [0.2.0](https://github.com/wp-stream/stream/releases/tag/0.2)

**Contexts**
* {Nav Menu Name}

**Actions**
* Created
* Updated
* Deleted
* Assigned
* Unassigned

## Posts

**Since:** [0.2.0](https://github.com/wp-stream/stream/releases/tag/0.2)

**Contexts**
* Posts
* Pages
* {Post Type Name}

**Actions**
* Created
* Updated
* Trashed
* Deleted

## Settings

**Since:** [0.7.0](https://github.com/wp-stream/stream/releases/tag/0.7)

**Contexts**
* Settings
* General
* Writing
* Reading
* Discussion
* Media
* Permalinks
* Network
* Stream
* Stream Network
* Stream Defaults
* Custom Background
* Custom Header

**Actions**
* Updated

## Taxonomies

**Since:** [0.7.0](https://github.com/wp-stream/stream/releases/tag/0.7)

**Contexts**
* {Taxonomy Name}

**Actions**
* Created
* Updated
* Deleted

## Users

**Since:** [0.2.0](https://github.com/wp-stream/stream/releases/tag/0.2)

**Contexts**
* Users
* Sessions
* Profiles

**Actions**
* Updated
* Created
* Deleted
* Password Reset
* Lost Password
* Log In
* Log Out

## Widgets

**Since:** [0.2.0](https://github.com/wp-stream/stream/releases/tag/0.2)

**Contexts**
* Widgets

**Actions**
* Added
* Removed
* Moved
* Created
* Deleted
* Deactivated
* Reactivated
* Updated
* Sorted

# Plugin Connectors

These connectors are bundled with Stream to track activity performed by certain plugins. Both Stream and the plugin must be activated at the same time in order for this activity to be logged.

## Advanced Custom Fields

**Home Page:** http://www.advancedcustomfields.com/

**Download:** https://wordpress.org/plugins/advanced-custom-fields/

**Since:** [2.0.0](https://github.com/wp-stream/stream/releases/tag/2.0.0)

**Contexts**
* Field Groups
* Fields
* Rules
* Options
* Values

**Actions**
* Created
* Updated
* Added
* Deleted

## bbPress

**Home Page:** http://bbpress.org

**Download:** https://wordpress.org/plugins/bbpress/

**Since:** [2.0.0](https://github.com/wp-stream/stream/releases/tag/2.0.0)

**Contexts**
* Settings

**Actions**
* Created
* Updated
* Activated
* Deactivated
* Deleted
* Trashed
* Restored
* Generated
* Imported
* Exported
* Closed
* Opened
* Sticked
* Unsticked
* Marked as spam
* Unmarked as spam

## BuddyPress

**Home Page:** http://buddypress.org

**Download:** https://wordpress.org/plugins/buddypress/

**Since:** [2.0.0](https://github.com/wp-stream/stream/releases/tag/2.0.0)

## Easy Digital Downloads

**Home Page:** https://easydigitaldownloads.com

**Download:** https://wordpress.org/plugins/easy-digital-downloads/

**Since:** [2.0.0](https://github.com/wp-stream/stream/releases/tag/2.0.0)

## Gravity Forms

**Home Page:** http://www.gravityforms.com

**Download:** _Premium only_

**Since:** [2.0.0](https://github.com/wp-stream/stream/releases/tag/2.0.0)

## Jetpack

**Home Page:** http://jetpack.me

**Download:** https://wordpress.org/plugins/jetpack/

**Since:** [2.0.0](https://github.com/wp-stream/stream/releases/tag/2.0.0)

## WooCommerce

**Home Page:** http://www.woothemes.com/woocommerce/

**Download:** https://wordpress.org/plugins/woocommerce/

**Since:** [2.0.0](https://github.com/wp-stream/stream/releases/tag/2.0.0)

## WordPress SEO by Yoast

**Home Page:** https://yoast.com/wordpress/plugins/seo/

**Download:** https://wordpress.org/plugins/wordpress-seo/

**Since:** [2.0.0](https://github.com/wp-stream/stream/releases/tag/2.0.0)