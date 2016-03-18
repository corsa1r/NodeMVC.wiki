NodeMVC framework uses Jade template to build his html output.

```js
    class UsersController {

        //$view module will be injected for you
        index($view) {
            //this will parse the template file "app/views/index.jade"
            return $view.render('index');
        }
    }
```