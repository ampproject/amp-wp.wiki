When [using "Native AMP" or "Paired Mode,"](https://github.com/Automattic/amp-wp/wiki/Adding-Theme-Support) WordPress commenting will work on AMP-enabled pages ([screencast](https://youtu.be/48KtvUm3AX0), [example page](https://ampdemo.xwp.io/2018/02/06/are-you-there-lebron-its-me-lebron-a-superstars-ultimate-pep-talk/)). 

## Using A Live List
By using `add_theme_support( 'amp', array( 'comments_live_list' => 'true' ) );` ([documentation](https://github.com/Automattic/amp-wp/wiki/Adding-Theme-Support)), you can prevent a page refresh after making a comment. It will simply appear, using an [amp-live-list](https://ampbyexample.com/components/amp-live-list/).

This requires wrapping your theme's [wp_list_comments()](https://codex.wordpress.org/Function_Reference/wp_list_comments) call in an `<amp-live-list>`. Here's [an example](https://github.com/xwp/ampconf/blob/develop/comments.php#L32).



