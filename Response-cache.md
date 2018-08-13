To speed up processing, AMP leverages [WordPress' object cache](https://codex.wordpress.org/Class_Reference/WP_Object_Cache) to get a web page that was previously processed.  Each time the content on a page changes or a new URL is processed, its web page output is cached for later retrieval.  We call this response caching.

## Automatically Disabling of the Response Cache

Certain web pages have randomly generated content.  The content can be created by a widget, shortcode, Gutenberg block, the theme, or a plugin.  For example, the Twenty Seventeen theme uses a random generator for setting unique HTML ID attributes.

What happens when the content changes?  It will not be found in the response cache.  The plugin must reprocess the content and store it into the cache.

In essence, the cache can fill up with old content.

The plugin monitors for this condition.  When it detects it, the response cache is automatically turned off.