By default, the script will be loaded from the `wp_footer` hook, but you can specify any other action hook as the third parameter.

```php
add_theme_support('soil-google-analytics', 'UA-XXXXX-Y', 'wp_head'); // script will load during wp_head
```

#### Dummy `ga()` Function

This module will initially load a dummy `ga()` function that takes all arguments passed to it, stores them in a variable, and logs them to the JavaScript console. Then it conditionally loads `analytics.js`.

By default, it will only load `analytics.js` when `WP_ENV` is set to `production` (or undefined) and the current user is not an administrator.

```php
add_filter('soil/loadGA', '__return_true'); // analytics.js is loaded
add_filter('soil/loadGA', '__return_false'); // analytics.js is not loaded
```