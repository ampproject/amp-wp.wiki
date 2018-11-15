There are two options you can follow to include analytics tags in your posts.

### Plugin Analytics Options

👉 For information on the JSON configuration supplied for Google Analytics, see [Adding Analytics to your AMP pages](https://developers.google.com/analytics/devguides/collection/amp-analytics/).

The plugin defines an analytics option to enable the addition of
[amp-analytics](https://www.ampproject.org/docs/reference/components/amp-analytics) in your posts. When the plugin is
 active, an AMP top-level menu appears in the Dashboard with one inner sub-menu called 'Analytics':

 ![Analytics options](images/amp-options-analytics.png)

 Selecting the `Analytics` sub-menu in the AMP options menu takes us to an Analytics Options entry page, where we can
  define the analytics tags we want to have, by specifying the vendor type (e.g. Parsely), and the associated  JSON 
  configuration.

 ![Analytics entires](images/analytics-option-entries.png)

Notice that the goal of this option of the plugin is to provide a simple mechanism to insert analytics tags;
 it provides very simple validation based solely on the validity of the JSON string provided. It is the users 
 responsibility to make sure that the values in the configuration string and the vendor type used are coherent with 
 the analytics requirements of their site . Please review the documentation in the [AMP project](https://github.com/ampproject/amphtml/blob/master/extensions/amp-analytics/amp-analytics.md) and in [AMPByExample](https://ampbyexample.com/components/amp-analytics/).
 
 The AMP Analytics options entry form provides a very simple validation feedback mechanism: if the JSON configuration 
 string entered is invalid (i.e. not valid  JSON), an error message (in red) is displayed below the title of the 
 options window and the entry form is reloaded:
    
![Analytics invalid input](images/invalid-input.png)
    
And, if the configuration provided is actually a valid JSON string, a success message (in green) is displayed at the 
top of the window below the title, and again the entry form is reloaded. 

![Analytics options saved](images/options-saved.png)

👉 For more on the JSON configuration supplied for Google Analytics, see [Adding Analytics to your AMP pages](https://developers.google.com/analytics/devguides/collection/amp-analytics/).

### Manually

In 'Classic' template mode, you can use the [amp_post_template_analytics](https://github.com/Automattic/amp-wp/blob/1b3bf237993de37eaa19be86d500a61e49759421/includes/admin/functions.php#L161) filter. This template mode is set either from selecting 'Classic' in 'AMP Settings' > 'Template Mode,' or from not calling `add_theme_support( 'amp' )`.

See the [section below](https://github.com/Automattic/amp-wp/wiki/Analytics#filtering-analytics-data-in-native-and-paired-mode) if you're using 'Native' or 'Paired' mode.

```php
add_filter( 'amp_post_template_analytics', 'xyz_amp_add_custom_analytics' );
function xyz_amp_add_custom_analytics( $analytics ) {
	if ( ! is_array( $analytics ) ) {
		$analytics = array();
	}

	// https://developers.google.com/analytics/devguides/collection/amp-analytics/
	$analytics['xyz-googleanalytics'] = array(
		'type' => 'googleanalytics',
		'attributes' => array(
			// 'data-credentials' => 'include',
		),
		'config_data' => array(
			'vars' => array(
				'account' => "UA-XXXXX-Y"
			),
			'triggers' => array(
				'trackPageview' => array(
					'on' => 'visible',
					'request' => 'pageview',
				),
			),
		),
	);

	// https://www.parsely.com/docs/integration/tracking/google-amp.html
	$analytics['xyz-parsely'] = array(
		'type' => 'parsely',
		'attributes' => array(),
		'config_data' => array(
			'vars' => array(
				'apikey' => 'YOUR APIKEY GOES HERE',
			)
		),
	);

	$analytics['alexa'] = array(
		'type' => 'alexametrics',
		'attributes' => array(),
		'config_data' => array(
			'vars' => array(
				'atrk_acct' => CUSTOMER_ACCOUNT_CODE,
				'domain' => 'example.com',
			),
		),
	);

	return $analytics;
}
```

Each analytics entry must include a unique array key and the following attributes:

- `type`: `(string)` one of the [valid vendors](https://github.com/ampproject/amphtml/blob/master/extensions/amp-analytics/amp-analytics.md#analytics-vendors) for amp-analytics.
- `attributes`: `(array)` any [additional valid  attributes](https://github.com/ampproject/amphtml/blob/master/extensions/amp-analytics/amp-analytics.md#attributes) to add to the `amp-analytics` element.
- `config_data`: `(array)` the [config data](https://github.com/ampproject/amphtml/blob/master/extensions/amp-analytics/amp-analytics.md#configuration) to include in the `amp-analytics` script tag. This is `json_encode`-d on output.

### Filtering Analytics Data In ‘Native’ and ‘Paired’ Mode

There’s a different filter for analytics data when there’s theme support. This could be from calling `add_theme_support( ‘amp’ )`, or from selecting ‘Native’ or ‘Paired’ from ‘AMP Settings’ > ‘Template Mode.’

When in ‘Native’ or ‘Paired’ mode, you can use the filter [amp_analytics_entries](https://github.com/Automattic/amp-wp/blob/b7affeb6758a142178d411a39e0d445a47eadd9a/includes/amp-helper-functions.php#L558), though this will also apply if there’s no theme support. If you are implementing analytics within a plugin, you may want to use this filter as well as the legacy [amp_post_template_analytics](https://github.com/Automattic/amp-wp/blob/1b3bf237993de37eaa19be86d500a61e49759421/includes/admin/functions.php#L161) in order to accomodate ‘Classic’ mode sites as well as ‘Native’ and ‘Paired’ sites.

The `amp_analytics_entries` filter’s only  parameter, `$analytics_entries`, is an array of associative array(s). Each associative array should have the following keys and values:

| Key  | Value Type  | Value Description  |
|---|---|---|
| `'type'` | string | [Analytics vendor](https://www.ampproject.org/docs/analytics/analytics-vendors), like 'googleanalytics' or 'nielsen' |
| `'config'` | string (valid JSON) | JSON-encoded data to be output inside the `<amp-analytics>` element's `<script type="application/json">` ([example](https://www.ampproject.org/docs/reference/components/amp-analytics#sending-data-to-an-analytics-vendor)) |

Here’s an example use of this filter:

```php
/**
* Filters the analytics data for <amp-analytics> elements.
*
* @link https://www.ampproject.org/docs/reference/components/amp-analytics
*
* @param array $analytics_entries[][] {
*     An array of associative array(s) of the analytics entries to output.
*
*     @type string $type   The analytics vendor, like 'googleanalytics' or 'nielsen'.
*     @type string $config JSON-encoded data to be output inside the <amp-analytics> element's <script type="application/json">.
* }
*/
add_filter( 'amp_analytics_entries', function( $analytics_entries ) {
	unset( $analytics_entries );
	return array(
		array(
			'type'   => 'googleanalytics',
			'config' => wp_json_encode( array(
				'requests' => array(
					'pageview' => 'https://example.com/view',
				),
				'triggers' => array(
					'trackPageview'   => array(
						'on'      => 'visible',
						'request' => 'pageview',
					)
				)
			) )
		),
		// There could be another array() here, for another <amp-analytics> element.
	);
} );
```
