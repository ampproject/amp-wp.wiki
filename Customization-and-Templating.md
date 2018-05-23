add_action( 'amp_post_template_css', 'hive_amp_my_additional_css_styles' );

function hive_amp_my_additional_css_styles( $amp_template ) {
    // only CSS here please...
    ?>
    .amp-wp-footer div {
      display: none;
  }

    .amp-wp-footer:after {
     content: "Copyright © 2018 | O.W.B Public Affairs Digest | publicaffairsdigest.com";
       color: #0a90cb;
}
    }
    <?php
}