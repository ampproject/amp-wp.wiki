AMP doesn't allow `<script>` tags, other than `<script type="application/json">` (like in [amp-bind](https://www.ampproject.org/docs/reference/components/amp-bind)). So this plugin will remove enqueued JavaScript files on AMP pages. 

Using [amp-bind](https://www.ampproject.org/docs/reference/components/amp-bind) can be an alternative to this. Here's an example of how to replace [these lines](https://github.com/Automattic/_s/blob/f5f3a0a05b8f72cb9f419d8c552bc56b78582da4/js/navigation.js#L33-L43) of JavaScript from the 'underscores' theme with [amp-bind](https://www.ampproject.org/docs/reference/components/amp-bind):

```js
button.onclick = function() {
	if ( -1 !== container.className.indexOf( 'toggled' ) ) {
		container.className = container.className.replace( ' toggled', '' );
		button.setAttribute( 'aria-expanded', 'false' );
		menu.setAttribute( 'aria-expanded', 'false' );
	} else {
		container.className += ' toggled';
		button.setAttribute( 'aria-expanded', 'true' );
		menu.setAttribute( 'aria-expanded', 'true' );
	}
};

```

That snippets operates on [the following lines from header.php](https://github.com/Automattic/_s/blob/f5f3a0a05b8f72cb9f419d8c552bc56b78582da4/header.php#L47-L51). When the `<button>` is clicked, it toggles the `aria-expanded` attributes and a class.
```js
<nav id="site-navigation" class="main-navigation"> <!-- container in JS file -->
	<button class="menu-toggle" aria-controls="primary-menu" aria-expanded="false"><?php esc_html_e( 'Primary Menu', '_s' ); ?></button> <!-- button in JS file -->
	<?php
	wp_nav_menu( array(
		'items_wrap' => '<ul id="%1$s" class="%2$s">%3$s</ul>', <!-- menu in JS file -->
		...

```

Note the comments after the elements above, which indicate which JS variables refer to them. The `items_wrap` argument is added, as this needs to be able to change the `<ul>` element.

We can set an `on` attribute for the `<button>`:
```php
on="tap:AMP.setState({primaryMenuExpanded: !primaryMenuExpanded})"
```

This will change the `primaryMenuExpanded` state. And the `container`, `button`, and `menu` will update based on that.

The `aria-expanded` attributes update based on the state:

```php
[aria-expanded]="primaryMenuExpanded? 'true' : 'false'"
```

The final markup is:
```php
<nav id="site-navigation" class="main-navigation" [class]="primaryMenuExpanded ? 'toggle main-navigation' : 'main-navigation'">
	<button on="tap:AMP.setState({primaryMenuExpanded: !primaryMenuExpanded})" class="menu-toggle" aria-controls="primary-menu" aria-expanded="false" [aria-expanded]="primaryMenuExpanded ? 'true' : 'false'"><?php esc_html_e( 'Primary Menu', '_s' ); ?></button>
	<?php
	wp_nav_menu( array(
		'items_wrap' => '<ul aria-expanded="false" [aria-expanded]="primaryMenuExpanded ? \'true\' : \'false\'" id="%1$s" class="%2$s">%3$s</ul>',
		...
```


