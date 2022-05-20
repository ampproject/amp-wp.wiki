## Getting started

### Requirements

To contribute to this plugin, you need the following tools installed on your computer:

* [Composer](https://getcomposer.org/) - to install PHP dependencies.
* [NVM](https://github.com/creationix/nvm/) - to install the correct [Node.js](https://nodejs.org/en/) version.
* [NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) - to install Javascript dependencies.

## Local environment

Since you need a WordPress environment to run the plugin, the quickest way to get up and running is to use the provided `wp-env` environment.

### Prerequisites

`wp-env` requires Docker to be installed. There are instructions available for installing Docker on [Windows 10 Pro](https://docs.docker.com/docker-for-windows/install/), [all other versions of Windows](https://docs.docker.com/toolbox/toolbox_install_windows/), [macOS](https://docs.docker.com/docker-for-mac/install/), and [Linux](https://docs.docker.com/v17.12/install/linux/docker-ce/ubuntu/#install-using-the-convenience-script).

### Installation

You can then clone this project somewhere on your computer and `cd` to the directory:

```sh
git clone git@github.com:ampproject/amp-wp.git amp
cd amp
```

Next, install the required version of Node using NVM:

```sh
nvm install
```

Then, install the required Javascript and PHP dependencies:

```sh
npm install
composer install
```

Finally, build the assets:

```sh
npm run build:js
```

### Usage

#### Starting the environment

In order to start the local environment, go to the plugin root directory and run the following command (note that Docker needs to be running beforehand): 

```sh
npm run env:start
```

`wp-env` will set up 2 independent environments for you:
- `development` available at http://localhost:8888 (Username: `admin`, Password: `password`)
- `tests` available at http://localhost:8889 (Username: `admin`, Password: `password`)

They both share the plugin files but use separate databases. Thanks to that, changes introduced by PHPUnit or E2E tests will not affect the `development` environment.

#### Stopping the environment

If you wish to stop the local environment, use the following command:

```sh
npm run env:stop
```

Note that the database **will not** be cleared when starting or stopping the environment. If you would like to clear the database you can run the following:

#### Resetting and destroying

```sh
npm run env:reset-site
```

You can also destroy Docker containers and volumes and start over by using:

```sh
npm run wp-env destroy
```

#### Using `wp-env` CLI directly

If you would like to use one of the `wp-env` CLI commands directly and you don't have `wp-env` installed globally, make sure to run the command via the npm script like:

```sh
npm run wp-env run cli bash
```


#### Using WP-CLI

You can run WP CLI commands using the `wp` script like:

```sh
npm run wp user list
```

The commands will be run in the development environment. To run a WP CLI command in the tests container, use the `wp-env` command directly:

```sh
npm run wp-env run tests-cli wp user list
```

#### More information

Please, refer to the `@wordpress/env` [README](https://github.com/WordPress/gutenberg/tree/trunk/packages/env#wp-env) for more information on how to use, extend, and troubleshoot `wp-env`.

## Developing the plugin

Whether you use the pre-existing local environment or a custom one, any PHP code changes will be directly visible during development.

However, for Javascript this involves a build process. To watch for any Javascript file changes and re-build it when needed, you can run the following command:

```sh
npm run dev
```

This way you will get a development build of the Javascript, which makes debugging easier.

To get a production build, run:

```sh
npm run build:js
```

### Branches

The branching strategy follows the [GitFlow schema](https://datasift.github.io/gitflow/IntroducingGitFlow.html); make sure to familiarize yourself with it.

All branches are named with with the following pattern: `{type}`/`{issue_id}`-`{short_description}`

*   `{type}` = issue Type label
*   `{issue_id}` = issue ID
*   `{short_description}` = short description of the PR

To include your changes in the next patch release (e.g. `2.0.x`), please base your branch off of the current release branch (e.g. `2.0`) and open your pull request back to that branch. If you open your pull request with the `develop` branch then it will be by default included in the next minor version (e.g. `2.x`).

### Code reviews

All submissions, including submissions by project members, require review. We use GitHub pull requests for this purpose. Consult [GitHub Help](https://help.github.com/articles/about-pull-requests/) for more information on using pull requests.

### Coding standards

All contributions to this project will be checked against [WordPress-Coding-Standards](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards) with PHPCS, and for JavaScript linting is done with ESLint.

To verify your code meets the requirements, you can run `npm run lint`.

You can also install a `pre-commit` hook via:

```sh
echo "set -e; composer run-script pre-commit" > .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

Or if running inside Lando:

```sh
echo "set -e; lando composer run-script pre-commit" > .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

This way, your code will be checked automatically before committing any changes.

_Todo: Opt to use Husky instead._

### Xdebug

By default Xdebug is started when running `npm run env:start`. Read more about [Xdebug in wp-env](https://github.com/WordPress/gutenberg/tree/trunk/packages/env#using-xdebug). 

#### VS Code

See Gutenberg's [Xdebug IDE Support](https://github.com/WordPress/gutenberg/tree/trunk/packages/env#xdebug-ide-support) docs.

#### PhpStorm/IntelliJ Configuration

When running Xdebug with PhpStorm, the `PHP_IDE_CONFIG` environment variable needs to be set. Running `npm run test:php:xdebug` will automatically include `PHP_IDE_CONFIG="serverName=amp"`. This allows you to create a server with the name of `localhost`, and also using `localhost` for the host and providing port `8888`:

<img width="933" alt="image" src="https://user-images.githubusercontent.com/134745/169415574-cab67ec7-fdcb-45ca-90c1-3268d92d15ca.png">

Path mappings should map `/var/www/html/wp-content/plugins/amp` to the repo on your filesystem.

Then under **Include path**, map your install path (found via `npm run wp-env install-path`) to 
`/var/www/wordpress-develop`, and then the `src` subdirectory to `/var/www/html`.

<img width="604" alt="image" src="https://user-images.githubusercontent.com/134745/169401560-13145b4d-9b05-49f8-8923-d67c32ce709b.png">

You'll want to make sure that this **Install path** is also included in your PHP **Include Path**:

<img width="757" alt="image" src="https://user-images.githubusercontent.com/134745/169401748-dbeeef76-40af-4d21-a5f2-9472f6964ebb.png">

The PHP Debug preferences may be configured as follows (which should be the default):

<img width="755" alt="image" src="https://user-images.githubusercontent.com/134745/169401870-7fb4db69-ea12-46b7-a4e1-59bd6105ba9e.png">

You now should be able to set a breakpoint and PhpStorm's debugger should pause once you've started listening for PHP Debug Connections via the telephone icon:

<img width="421" alt="image" src="https://user-images.githubusercontent.com/134745/169417178-23efa65d-7c6f-423c-b46c-d7226a0ffd4d.png">

The debugger should be invoked both via web connections to `http://localhost:8888` as well as PHPUnit runs via `npm run -s test:php:xdebug` (see below).

### Tests

#### PHP Unit Tests

The AMP plugin uses the [PHPUnit](https://phpunit.de/) testing framework to write unit and integration tests for the PHP part. PHPUnit is run in the tests instance provided by `wp-env`.

To run the full test suite, you can use the following command:

```sh
npm run test:php
```

Tip: Add the `--silent`/`-s` argument to reduce the noise when running commands via npm.

You can also just run test for a specific function or class by using something like this:

```sh
npm run -s test:php --args="--filter=AMP_Theme_Support"
```

Note that you should pass any additional arguments to PHPUnit via the `--args` as presented in the example above. 

To run PHPUnit tests with Xdebug running:

```sh
npm run -s test:php:xdebug
```

See `npm run test:php:help` to see all the possible options.

#### JavaScript Unit Tests

[Jest](https://jestjs.io/) is used as the JavaScript unit testing framework.

To run the full test suite, you can use the following command:

```sh
npm run test:js
```

You can also watch for any file changes and only run tests that failed or have been modified:

```sh
npm run test:js:watch
```

See `npm run test:js:help` to get a list of additional options that can be passed to the test runner.

#### End-to-End Tests

This project leverages the local `wp-env` tests instance to facilitate end-to-end (E2E) testing using Puppeteer. Note that E2E and PHPUnit tests use different databases. This way they won't interfere with each other.

To run the full test suite, you can use the following command:

```sh
npm run test:e2e
```

You can also watch for any file changes and only run tests that failed or have been modified:

```sh
npm run test:e2e:watch
```

Want to run a specific test? Use the [Jest CLI options](https://jestjs.io/docs/cli) to filter the test suites to be run:

```sh
npm run test:e2e -- -t "Template Mode selector on AMP Settings screen"
```

For debugging purposes, you can also run the E2E tests in non-headless mode:

```sh
npm run test:e2e:interactive
```

Note that this will also slow down all interactions during tests by 80ms. You can control these values individually too:

```sh
PUPPETEER_HEADLESS=false npm run test:e2e # Interactive mode, normal speed.
PUPPETEER_SLOWMO=200 npm run test:e2e # Headless mode, slowed down by 200ms.
```

Sometimes one might want to test additional scenarios that aren't possible in a WordPress installation out of the box. That's why the test setup allows for for adding some utility plugins that can be activated during E2E tests.

For example, such a plugin could create a custom post type and the accompanying E2E test would verify that block validation errors are shown for this custom post type too.

These plugins can be added to `tests/e2e/plugins` and then activated as part of the E2E test.

#### Testing media and embed support

The following script creates a post in order to test support for WordPress media and embeds:

```sh
npm run wp eval-file wp-content/plugins/amp/bin/create-embed-test-post.php
```

After running the script, go to the URL that is output in the command line.

#### Testing widgets support

The following script adds an instance of every default WordPress widget to the first registered sidebar:

```sh
npm run wp eval-file wp-content/plugins/amp/bin/add-test-widgets-to-sidebar.php
```

After running the script, there will be a message indicating which sidebar has the widgets. Please visit a page with that sidebar.

#### Testing comments support

The following script creates a post with comments in order to test support for WordPress comments:

```sh
npm run wp eval-file wp-content/plugins/amp/bin/create-comments-on-test-post.php
```

After running the script, go to the URL that is output in the command line.

#### Testing Gutenberg block support

The following script creates a post with all core Gutenberg blocks:

```sh
npm run wp eval-file wp-content/plugins/amp/bin/create-gutenberge-test-post.sh
```

After running the script, go to the URL that is output in the command line.

## Updating allowed tags and attributes

The file `class-amp-allowed-tags-generated.php` has the AMP specification's allowed tags and attributes. It's used in sanitization.

To update that file, perform the following steps:

1. `cd` to the root of this plugin
2. Run `./bin/amphtml-update.sh` (or `lando ssh -c './bin/amphtml-update.sh'` if using Lando).
3. Review the diff.
4. Update tests based on changes to the spec.
5. Commit changes.

This script is intended for a Linux environment like [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV) or [Lando wordpressdev](https://github.com/GoogleChromeLabs/wordpressdev).


## Creating a plugin build

To create a build of the plugin for installing in WordPress as a ZIP package, run:

```sh
npm run build:prod
```

This will create an `amp.zip` in the plugin directory which you can install. The contents of this ZIP are also located in the `build` directory which you can `rsync` somewhere as well if needed.

You can also build the plugin in development mode (for unminified scripts and styles):

```sh
npm run build:dev
```