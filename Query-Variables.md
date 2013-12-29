The RSS and JSON feeds can both accept the same query vars to allow you to customize the output of the feed.

### date
  * string
  * Format: 2013/12/29

### date_from
  * string
  * Format: 2013/12/29, leans heavily on date_to

### date_to
  * string
  * Format: 2013/12/29, leans heavily on date_from

### author
  * int
  * Format: requires author ID

### records_per_page
  * int
  * Format: number of items you want to return in the feed

### ip
  * string
  * Format: 192.168.0.1

### search
  * string
  * Format: any string which is contained in the **Summary only**

### order
  * bool
  * Format: asc or desc ( desc by default )

### orderby
  * strong
  * Format: allowed values: 'ID', 'site_id', 'object_id', 'author', 'summary', 'visibility', 'parent', 'type', 'created'

