The `Singleton` class is a simple implementation of the Singleton pattern.

## Define a class extending Singleton

```php
use WP_Statistics\Components\Singleton;

class MyClass extends Singleton {
    public function doSomething() {
        echo "Doing something!";
    }
}
```

## Use the Singleton instance

```php
$instance1 = MyClass::instance();
$instance1->doSomething();  // Outputs: Doing something!

$instance2 = MyClass::instance();

// Both instances are the same
var_dump($instance1 === $instance2);  // Outputs: bool(true)
```