Here are some requirements for using a `<form method="post">`. See the [AMP documentation](https://www.ampproject.org/docs/reference/components/amp-form) for more details.

* The [action-xhr attribute](https://www.ampproject.org/docs/reference/components/amp-form#action-xhr) is required in order to submit a POST request. The form will then use XHR, without a page refresh. This enables using a template or an [amp-live-list](https://www.ampproject.org/docs/reference/components/amp-live-list) to display the response.
* In the back-end handler for this request, you may use [wp_send_json()](https://codex.wordpress.org/Function_Reference/wp_send_json), or a function that calls that. Like [wp_send_json_success()](https://codex.wordpress.org/Function_Reference/wp_send_json_success) ([example](https://github.com/Automattic/amp-wp/blob/1e2cd22f1bfe8ab9d833c901e02111120f52fe72/includes/class-amp-theme-support.php#L433)).
* Otherwise, call [wp_redirect()](https://developer.wordpress.org/reference/functions/wp_redirect/) at the end of the back-end handler. The plugin will [intercept the redirect](https://github.com/Automattic/amp-wp/blob/1e2cd22f1bfe8ab9d833c901e02111120f52fe72/includes/class-amp-theme-support.php#L486), add [response headers](https://github.com/Automattic/amp-wp/blob/1e2cd22f1bfe8ab9d833c901e02111120f52fe72/includes/class-amp-theme-support.php#L514), and call [wp_send_json_success()](https://codex.wordpress.org/Function_Reference/wp_send_json_success).

* There's no need to enqueue the required [amp-form script](https://cdn.ampproject.org/v0/amp-form-latest.js), as this plugin will do that when it finds a `<form>`. The same applies to all AMP components.


