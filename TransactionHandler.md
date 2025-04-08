The `TransactionHandler` class manages MySQL transactions using WordPress's `$wpdb` instance.  

It ensures that operations either complete fully or roll back entirely on failure, maintaining database consistency during critical operations like schema changes or data migrations.

## 🔨 Constructor

```php
use WP_Statistics\Service\Database\Managers\TransactionHandler;

global $wpdb;
// Create a transaction handler using the global $wpdb instance.
$transactionHandler = new TransactionHandler($wpdb);
```

## ▶️ Begin Transaction

```php
// Start a new transaction.
$transactionHandler->beginTransaction();
```

## ✅ Commit Transaction

```php
// Commit the current transaction.
$transactionHandler->commitTransaction();
```

## ❌ Rollback Transaction

```php
// Rollback all operations since the last beginTransaction().
$transactionHandler->rollbackTransaction();
```

## 🔐 Execute a Safe Operation in Transaction

```php
use WP_Statistics\Service\Database\Managers\TransactionHandler;

global $wpdb;
$transactionHandler = new TransactionHandler($wpdb);

// Perform multiple queries safely within a transaction.
$transactionHandler->executeInTransaction(function () use ($wpdb) {
    // Safe multi-step DB operation
    $wpdb->insert('wp_statistics_sample', [
        'name'  => 'entry1',
        'count' => 1,
    ]);

    $wpdb->update('wp_statistics_sample', [
        'count' => 2
    ], [
        'name' => 'entry1'
    ]);
});
```

## 🧪 Manual Transaction Control Example

```php
use WP_Statistics\Service\Database\Managers\TransactionHandler;

global $wpdb;

// Instantiate the transaction handler
$transactionHandler = new TransactionHandler($wpdb);

try {
    // Begin the transaction manually
    $transactionHandler->beginTransaction();

    // Run one or more SQL operations
    $wpdb->insert('wp_statistics_sample', [
        'name'  => 'test',
        'count' => 1,
    ]);

    $wpdb->update('wp_statistics_sample', [
        'count' => 2,
    ], [
        'name' => 'test',
    ]);

    // Commit changes if all operations succeed
    $transactionHandler->commitTransaction();
} catch (\Exception $e) {
    // If anything fails, rollback all operations
    $transactionHandler->rollbackTransaction();

    // Optional: log or throw the error
    error_log('Transaction failed: ' . $e->getMessage());
}
```

## 💡 Notes

- **Transaction State:** Internal transaction state is tracked and resets after each `commit` or `rollback`.
- **Autocommit Handling:** The class ensures autocommit mode is properly set before and after transactions, providing safe and predictable behavior.
