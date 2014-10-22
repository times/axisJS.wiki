[Yeoman](http://yeoman.io/) is a nodeJS-based commandline tool for quickly scaffolding out webapps. We use its [angularJS](http://www.angularjs.org) generator, [`generator-angular`](http://github.com/yeoman/generator-angular), to build, test and optimise axisJS. You don't need `yo` or `generator-angular` installed to use, build or test axisJS, however, they're both very useful to have if you plan to contribute new directives, services or tests to axisJS.

Additionally, [`bower`](http://www.bower.io) is used for client-side package management (further, the entire axisJS project can be added as a dependency via `bower install axisjs --save`).

## Installing nodeJS

While there are a multitude of ways to install nodeJS, the easiest is via the packages on [nodejs.org](http://nodejs.org/download/).

Another good method on OS X is [via Homebrew](http://thechangelog.com/install-node-js-with-homebrew-on-os-x/).

Once you have `node` and `npm` installed, continue to the next part.

## Installing `yo`, `generator-angular` and `bower`

At the CLI, type the following:

`$ npm install -g yo generator-angular bower`

If you get permissions errors, try adding `sudo` to the beginning of the above.