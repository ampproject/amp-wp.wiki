As noted in [Adding Theme Support](Adding-Theme-Support.md), the baseline experience after enabling AMP on an existing theme is that it largely behaves as if JavaScript is disabled in the user's browser. Many themes and plugins already have fallbacks in case JavaScript is not available so that will serve them well in AMP. Therefore, most of the work entailed is to progressively enhance a theme for AMP to restore features that were lost during this graceful no-JS degradation to AMP. These enhancements for AMP generally involve the use of modern CSS selectors (e.g. `:focus-within`), AMP components (e.g. [`amp-carousel`](https://www.ampproject.org/docs/reference/components/amp-carousel) and [`amp-position-observer`](https://www.ampproject.org/docs/reference/components/amp-position-observer)), or AMP scripting via [`amp-bind`](https://www.ampproject.org/docs/reference/components/amp-bind). With these you can achieve full feature parity in AMP with the same interactivity you expect normally in a theme. This page documents some of the common solutions.

## Hamburger Menu Toggle

On many themes when the template is served in a narrow viewport (e.g. on mobile) the nav menu is hidden behind a “hamburger” button to reveal it. This usually involves enqueueing some jQuery-based JavaScript code that does:

```js
$( '#menu-toggle' ).on( 'click', function() {
	var button = $( this ), nav = $( '#site-header-menu' );
	button.toggleClass( 'toggled-on' );
	nav.toggleClass( 'toggled-on' );
	button.attr( 'aria-expanded', button.hasClass( 'toggled-on' ) ? 'true' : 'false' );
	nav.attr( 'aria-expanded', button.hasClass( 'toggled-on' ) ? 'true' : 'false' );
} );
```

Since this custom JS is not available in AMP, an alternative is needed. The AMP alternative will have the benefit of not requiring any blocking JavaScript, such as the preceding example required (2 external scripts). The solution here is to use [`amp-bind`](https://www.ampproject.org/docs/reference/components/amp-bind). The `amp-bind` component lets you write a subset of JavaScript in which you define some state on the page (`amp-state`), manipulate the state (`AMP.setState()`), and then react to changes to the state (via the bracketed binding attributes).

Here's an example of defining a `navMenuExpanded` state property with a default value of `false`. Then there is a `button` which has an AMP `on` attribute that takes calls `AMP.setState()` to toggle the `navMenuExpanded` state when the user does a `tap` on it. Then both the `button` and the `nav` have their `class` and `aria-expanded` attributes bound to changes to the `navMenuExpanded` state so they get updated when it changes:

```html
<amp-state id="navMenuExpanded">
	<script type="application/json">false</script>
</amp-state>

<button
	class="menu-toggle"
	on="tap:AMP.setState( { navMenuExpanded: ! navMenuExpanded } )"
	[class]="'menu-toggle' + ( navMenuExpanded ? ' toggled-on' : '' )"
	aria-expanded="false"
	[aria-expanded]="navMenuExpanded ? 'true' : 'false'"
>
	<?php _e( 'Menu', 'example' ); ?>
</button>

<nav
    class="site-header-menu"
    [class]="'site-header-menu' + ( navMenuExpanded ? ' toggled-on' : '' )"
    aria-expanded="false"
    [aria-expanded]="navMenuExpanded ? 'true' : 'false'"
>
    <?php wp_nav_menu( /* ... */ ); ?>
</nav>
```

Naturally if you intend to serve this markup in non-AMP responses as well, you would want to wrap the AMP-specific elements and attributes in `if ( is_amp_endpoint() )` conditionals.

# Resources

* See [pull request](https://github.com/xwp/wordpress-develop/pull/307) for adding AMP support for core themes.
* See [pull request](https://github.com/Automattic/_s/pull/1286) for adding AMP support to the underscores starter theme.
* See [WP Rig](https://wprig.io/) which has built-in support for AMP.
