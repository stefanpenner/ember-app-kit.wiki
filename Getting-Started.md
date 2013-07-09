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

## Extras