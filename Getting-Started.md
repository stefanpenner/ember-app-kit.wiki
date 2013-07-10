## Installing

Ember App Kit's primary build tool is [Grunt](http://gruntjs.com), a build tool written in Node.js. If you don't already have Node installed, you can get it from [nodejs.org](http://nodejs.org/) or your package manager of choice (including [Homebrew](http://mxcl.github.io/homebrew/) on OSX).

Once you've installed Node, you'll need to install the Grunt command-line tool globally with `npm install -g grunt-cli`. After that, clone the repo or [download it as a zip](https://github.com/stefanpenner/ember-app-kit/archive/master.zip) to get started with the template.

In the folder for your new project, run `npm install` to install the dependencies Grunt relies on to build. Once your dependencies are installed, you should be able to simply run `grunt server` and navigate to `http://0.0.0.0:8000` to see your new app in action.

## Developing

### ES6 Modules & the resolver

Rather than use AMD (Require.js) or CommonJS (Browserify) modules, apps built using the Ember App Kit use [ES6 modules](http://www.thomasboyt.com/2013/06/21/es6-module-transpiler), which are built through the [ES6 module transpiler](https://github.com/square/es6-module-transpiler). This means that you can build your apps using syntax that will be used in future JavaScript versions, but output AMD modules that can be used by existing JS libraries.

If you've built Ember.js apps before, you're probably used to stuffing everything into a global namespace, following naming conventions so the app can automatically resolve its dependencies (for example, `App.FooRoute` would know to render `App.FooView` by default). Using the [custom resolver](https://github.com/stefanpenner/ember-app-kit/blob/master/vendor/loader.js), Ember App Kit apps have similar abilities, but using ES6 modules instead of a global namespace.

For example, this route definition in `app/routes/index.js`:

```js
var IndexRoute = Ember.Route.extend({
  model: function() {
    return ['red', 'yellow', 'blue'];
  }
});

export default IndexRoute;
```

Will be built to a module called `routes/index`. Using the resolver, when Ember looks up the index route, it will find this module and use the `IndexRoute` object that it exports.

Of course, while automatic resolving is awesome, you can always manually require dependencies with the following syntax:

```js
import MyModel from "models/foo-model";
```

Which will load the default export (aliased as `MyModel`) from `app/models/foo-model.js`.

## Testing

The default tests in Ember App Kit use the [QUnit](http://qunitjs.com/) library for testing. The included tests demonstrate how to write both unit tests, along with acceptance/integration tests using the new [ember-testing package](http://ianpetzer.wordpress.com/2013/06/14/getting-started-with-integration-testing-ember-js-using-ember-testing-and-qunit-rails/).

To run the tests in your browser, you can simply run `grunt server` and navigate to `http://0.0.0.0:8000/tests`. Note that just like your app, your tests will auto rebuild when `grunt server` is running.

### Karma

The app kit comes with a premade configuration file for running tests in [Karma](http://karma-runner.github.io/0.8/index.html). Karma is a test runner developed by Google for easier cross-browser testing. By default, the `karma` task comes with three tasks:

* `grunt karma:ci` runs your tests in [PhantomJS](http://phantomjs.org/), and is intended primarily for running on a CI server (such as Travis CI).
* `grunt karma:test` runs your tests in Google Chrome, and also watches your app for changes. *For best results with this, run `grunt server` as a separate process to auto-rebuild your application!*
* `grunt karma:browser` runs your tests once in Chrome, Chrome Canary, Safari, Firefox, and PhantomJS.

To modify these tasks, edit `tasks/options/karma.js`.

### Travis CI

The app kit comes with a premade `.travis.yml` to run your tests on [Travis CI](https://travis-ci.org/). Travis CI will run the `test` script specified in your `package.json` file. By default, this is is set to `grunt build:debug && grunt karma:ci`.

## Extras

These are optional features your app can use.

### LESS or Sass

You can use [LESS](http://lesscss.org/) or [Sass](http://sass-lang.com/) *(scss only)* by uncommenting either task's entry in `Gruntfile.js` and installing the appropriate Grunt plugin (`grunt-contrib-less` or `grunt-sass`). By default, their tasks are configured to simply compile all of the `*.less*` or `*.scss` files in `app/styles` to `app.css` in your output.

### CoffeeScript

The ES6 module transpiler has full support for [CoffeeScript](http://coffeescript.org/), and Ember App Kit does too. Simply uncomment the `coffee` entry in `Gruntfile.js` and install `grunt-contrib-coffee`. CoffeeScript can be used in both your app's source and in tests.
