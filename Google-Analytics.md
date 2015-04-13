By default, the script will be loaded from the `wp_footer` hook, but you can specify any other action hook as the third parameter.

```php
add_theme_support('soil-google-analytics', 'UA-XXXXX-Y', 'wp_head'); // script will load during wp_head
```

#### Dummy `ga()` Function

This module will load a dummy `ga()` function for non-administrators as well as in non-`production` environments (when `WP_ENV` is defined). The function takes all arguments passed to it and logs them to the JavaScript console.

You can override whether the dummy function is displayed via the `soil/dummyGA` filter.

```php
add_filter('soil/dummyGA', '__return_true');  // Appends a dummy `ga()` function
add_filter('soil/dummyGA', '__return_false'); // Appends H5BP's GA snippet
```