Say you have a template in _app/templates/index.hbs_ which contains
```html
{{view App.FooView}}
```
and you have defined `App.FooView` in the file _app/views/foo.js_. In order to use this view, you'll need to import the code into one of your JavaScript files that Ember will execute on the way to rendering the index page.
```javascript
import x from 'appkit/views/foo'  //remember that the 'appkit' modulePrefix was defined in the app/app.js file
```
If you have defined the `IndexRoute` ( _app/routes/index.js_ ), `IndexController` ( _app/controllers/index.js_ ) or `IndexView` ( _app/views/index.js_ ), then you can add the **import** statement to any one of these files. However, keep in mind that if you don't actually need to define any one of these classes, you will still need to export the corresponding Ember object as a default. Otherwise, you will get a JavaScript run time error: **Uncaught TypeError: Cannot read property 'create' of undefined**.

So in this example, it would make sense to import `App.FooView` into the _app/views/index.js_ file. If we don't need to create a custom `IndexView` for our app, we export Ember's View Class:
```javascript
import x from 'appkit/views/foo'
export default Ember.View
// the file is otherwise empty because we don't need custom behavior from the IndexView
```