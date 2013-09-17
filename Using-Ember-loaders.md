There's another way to require or load files besides calling `import`.

Let's take a look at the ember-app-kit example:
## routes.js
```javascript
function Routes() {
  this.route('login');
  this.resource('orders', function() {
    this.resource('order', { path: '/:order_id' });
  });
  this.route('logout');
}
```
Let's define some routes and controllers:
```html
--app
|--controllers
|----order.js
|----orders.js
|--models
|----model.js
|--routes
|----order.js
|----orders.js
```

You have several ways of requiring objects in your Ember app:
+ call `this.controllerFor` in `setupController` hook, like so:
```javascript
var OrderRoute = Ember.Route.extend({
  setupController: function() {
    // this.controllerFor('orders'); // gives you an instance of OrdersController back
  }
});
export default OrderRoute;
```
Note, that you should use `controllerFor` only in your `router`.

+ add `needs` property to your `controller`:
```javascript
var OrderController = Ember.ObjectController.extend({
  needs: ['orders'],
  init: function() {
    this._super();
    // this.get('controllers.orders'); // gives you an instance of OrdersController back
  }
});
export default OrderController;
```

+ use `container` to look instance of ember object up:
```javascript
var OrderRoute = Ember.Route.extend({
  setupController: function() {
    // this.container.lookup('route:order'); // gives you an instance of OrderRoute back
    // this.container.lookup('controller:order'); // gives you an instance of OrderController back
    // this.container.lookup('template:order'); // gives you an instance of OrderTemplate back
  }
});
export default OrderRoute;
```

+ use `container` to look up an ember object:
```javascript
var OrderRoute = Ember.Route.extend({
  setupController: function() {
    // this.container.lookupFactory('route:order'); // gives you OrderRoute type back
    // this.container.lookupFactory('controller:order'); // gives you OrderController type back
  },
  model: function() {
    // this.container.lookupFactory('model:order') // gives you Order type back
  }
});
export default OrderRoute;
```