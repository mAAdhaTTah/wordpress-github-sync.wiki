Now that you're syncing your posts to GitHub, you probably want to customize how that process works.

# Available Filters

* `wpghs_commit_msg_full`
    * This is the commit message for doing a full site export. The filter passes in the current commit message. You should return a string with your custom commit message.
* `wpghs_commit_msg_single` (with Post, a WPGHS_Post object)
    * This is the commit message when exporting a single post. The filter passes in the current commit message and the WordPress_GitHub_Sync_Post object currently being exported. You should return a string with your custom commit message.
* `wpghs_commit_msg_delete` (with Post, a WPGHS_Post object)
    * This is the commit message when deleting a single post. The filter passes in the current commit message and the WordPress_GitHub_Sync_Post object currently being exported. You should return a string with your custom commit message.
* `wpghs_directory_unpublished` (with Post, a WPGHS_Post object)
    * This is the directory for exporting unpublished posts. The filter passes in the current directory (`_drafts`) and the WordPress_GitHub_Sync_Post object currently being exported. You should return a string with your custom drafts folder name.
* `wpghs_directory_published` (with Post, a WPGHS_Post object)
    * This is the directory for exporting published posts. The filter passes in the current directory, which is based on the post_type, and the WordPress_GitHub_Sync_Post object currently being exported. You should return a string with your custom published folder name.
* `wpghs_filename` (with Post, a WPGHS_Post object)
    * This is the filename for exporting posts. The filter passes in the current filename, which is post_name (i.e. the slug), and the WordPress_GitHub_Sync_Post object currently being exported. You should return a string with your custom filename.
    * **WARNING:** When using this filter, make sure you do NOT modify filenames for the default `post` post_type. Currently, we're parsing the filename on import to delete removed GitHub posts. This should change in the near future, but for now, make sure you only change filenames for non-`post` posts.
* `wpghs_post_meta` (with Post, a WPGHS_Post object)
    * This is the meta array which gets converted to the YAML frontmatter on export. The filter passes in the current meta array and the WordPress_GitHub_Sync_Post object currently being exported.
    * By default the YAML frontmatter catches all the post's meta, but exclude any that begin with `_`, as that is considered private. If you'd like to export that data, you should merge any additional meta into the array and return the new array.
    * Make sure the array key for your new meta matches the `meta_key` of the `post_meta`. Do **NOT** modify or remove any of the default keys in the array, as they are required by WordPress<-->GitHub Sync. These are listed below:
        * 'ID'
        * 'post_title'
        * 'author'
        * 'post_date'
        * 'post_excerpt'
        * 'layout'
        * 'permalink'
        * 'published'
* `wpghs_content_export` (with a string, the post's content)
    * This filter is fired before the post content is exported from WordPress. Use it to make any last conversions before the content is exported. **Make sure you reverse the conversion on the import hook.**
* `wpghs_content_import` (with a string, the post's content)
    * This filter is fired before the post content is imported from GitHub. Use it to reverse any conversions made on export to GitHub.
* `wpghs_line_endings` (with a string, the Unix line ending `"\n"`)
    * This filter returns the line ending the posts exported to GitHub are normalized to. Use it to set your preferred default line ending.
* `wpghs_pre_import_args` (with an array, the `wp_{insert/update}_post` arguments, and a WPGHS_Post object)
    * This filter is fired before imported posts are are saved to the database. Use it to add arguments to the update/insert calls.
* `wpghs_pre_import_meta` (with an array, the postmeta to save, and a WPGHS_Post object)
    * This filter is called before the post meta is saved to the object. Use it to save the post meta to another location and return only the data you want to save to the post's meta.
* `wpghs_sync_branch` (with a string, `'master'`)
    * The branch the WordPress install should sync itself with.
* `wpghs_commit_msg_tag` (with a string, `'wpghs'`)
    * A tag appended to the end of the commit message which is appended with a ` - `. The tag is used to validate whether the commit has been synced to this WordPress install yet.

# Using the WordPress_GitHub_Sync_Post object

Many of the above filters make our custom post object available to you as well. Check out the [source](https://github.com/benbalter/wordpress-github-sync/blob/master/lib/post.php) to see what methods are available. If you'd like to access the WP_Post object directly, that is available as the `post` property in our custom post object.