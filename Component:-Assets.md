The `Assets` class manages the enqueuing and registering of scripts and styles.

## Enqueue a script

```php
use WP_Statistics\Components\Assets;

Assets::script(
    'admin-dashboard',
    'js/admin-dashboard.js',
    ['jquery'],
    ['ajaxurl' => admin_url('admin-ajax.php')],
    true  // Load in footer
);
```

## Register a script

```php
Assets::registerScript(
    'chart-js',
    'js/chart.min.js',
    [],
    '3.7.1'
);
```

## Enqueue a style

```php
Assets::style(
    'admin-styles',
    'css/admin.css',
    [],
    'all',
    false,
    WP_STATISTICS_URL
);
```