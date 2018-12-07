![](https://cdn-std.dprcdn.net/files/acc_607977/cYjlOd)

The AMP Stories Editor is an experiment in immersive storytelling. We’ve taken the current state of nested blocks in Gutenberg and applied a streamlined UX with the forward-facing technology of AMP components to create something wonderful.

![](https://cdn-std.dprcdn.net/files/acc_607977/wcahYN)

## Introduction

### What are AMP Stories?

AMP Stories offer a powerful visual format to bring interactivity with rich media content. Our goal with this experimental project is to harness the power of WordPress content creation to enable authoring of AMP Stories as an immersive visual format.

### Why AMP Stories in WordPress?

WordPress as a platform brings the creation process of building AMP Stories to more users. 

Building on top of WordPress, and specifically the new Gutenberg editor available in WordPress 5.0, allows the AMP Stories creation process to benefit from the rich media management architecture available in WordPress. 


In Gutenberg everything is a block. This makes it easy to create rich post layouts, provide enhanced authoring tools (word count, color contrast, document outlines, etc.), and extend with custom blocks. 

[Learn more about Gutenberg](https://wordpress.org/gutenberg/)

## Summary of capabilities

We’ve leveraged the automatic sanitization of HTML to AMP provided by the AMP plugin. Because AMP Stories are nested AMP components in an immersive visual format, quite a bit comes out of the box. This includes:

* Creating and removing new AMP Story pages
* Creating and removing new layers for your AMP Stories
* Ordering layers and pages 
* Managing your content overall as part of WordPress
* Creating new elements for layers, such as headlines, paragraphs, videos, images.
* Basic color management for elements, opacity
* Quotes, emoji (yay!)

## Creating your first story

Once you have the AMP Stories branch of the AMP plugin installed, you can play with creating your first story. So, let’s get started!

**Step 1:** In the WordPress admin sidebar navigate to AMP Stories > Add New

**Step 2:** You’ll now see an interface that may look familiar to you, using Gutenberg as its foundation. Here’s a quick snapshot of what’s going on:

![](https://cdn-std.dprcdn.net/files/acc_607977/jbK5b2)

**Step 3:** From here let’s go ahead and add an image, with some text on top, to our first page. 

![](https://cdn-std.dprcdn.net/files/acc_607977/S2BmxX)

Step 4: Now, let’s add a second page to the story. You can just scroll down and see a button for adding a page. 

![](https://cdn-std.dprcdn.net/files/acc_607977/S2BmxX)

## Examples of features

Following are a few short videos walking through some of the features in AMP Stories. Each links out to a YouTube video. 

* [Walkthrough of the editor](https://youtu.be/5N3yWKFM9Zk)
* [Re-arranging layers in AMP Stories]()
* [Adding images](https://www.youtube.com/watch?v=Y5WucwTlGIM)
* [Adding pages](https://youtu.be/8jeKqGzMnRI)
* [Showcase of a complete story](https://studio.youtube.com/video/r_Rij2Q7sjk/edit)

## Local Build Instructions for AMP Stories

Some development may have occurred since we’ve last updated the formal release. We suggest you grab the latest development release by building your own, with these simple instructions:

1. Inside a WordPress install with Gutenberg, set up a local development copy of the AMP plugin (see the [Contributing guidelines](https://github.com/Automattic/amp-wp/blob/develop/contributing.md#contributing) for the official build instructions.)
1. If you haven’t yet, be sure to run `composer install` and `npm install` and `npm run` build to finish compiling the plugin.
1. Get the freshest copy of all remote branches by running `git fetch`.
1. Checkout a copy of the `amp-stories` branch by running `git checkout amp-stories`.
1. Check for additional npm packages by running  `npm install`.
1. Re-compile the plugin by running `npm run build`.

That's it!