We use [Timber](https://upstatement.com/timber/) for all of our theme development. Below are all the additional Twig filters we provide:

1. **markdown** - Parse plain text into HTML using markdown syntax. Usually used in conjunction with ACF.  
`{{ post.my_custom_field | markdown }}`

These functions only available when WP_DEBUG is set to true in config:

1. **dump** - Show all values of the object. `{{ post | dump }}`

1. **methods** - Show all functions attached to the object. Very useful because Timber's documentation is lacking.  
`{{ post | methods }}`