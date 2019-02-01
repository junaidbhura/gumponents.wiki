# Gumponents Setup

Download and install this plugin. That's it! 🎉

## Add Gumponents as a dependency

Make sure to add `gumponents` as a dependency when you're enqueueing your editor assets:

```php
wp_enqueue_script(
    'your-script',
    plugins_url( 'path/to/blocks.js', __FILE__ ),
    array(
        ...
        'gumponents', // That!
        ...
    ),
);
```

## Add Gumponents to your blocks

Gumponents are available as a global `gumponents` object to use in your JavaScript, for example:

```js
const { PostRelationshipControl } = gumponents.components;
```