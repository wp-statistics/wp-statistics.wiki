The `TableHandler` class manages the creation, alteration, and deletion of database tables using a structured schema-based approach.

## 📌 Create a Single Table

```php
use WP_Statistics\Service\Database\Managers\TableHandler;

// Creates the table wp_statistics_sample if it doesn't exist
TableHandler::createTable('sample', [
    'columns' => [
        'id'      => 'BIGINT(20) UNSIGNED NOT NULL AUTO_INCREMENT',
        'name'    => 'VARCHAR(100) NOT NULL',
        'created' => 'DATETIME NOT NULL',
    ],
    'constraints' => [
        'PRIMARY KEY (id)',
    ]
]);
```

## 🔧 Alter an Existing Table

**Add a Column**

```php
use WP_Statistics\Service\Database\Managers\TableHandler;

// Adds a nullable "browser" column
TableHandler::alterTable('sample', 'add', [
    'browser' => 'VARCHAR(100) NULL'
]);
```

**Modify a Column**

```php
// Changes the column size
TableHandler::alterTable('sample', 'modify', [
    'name' => 'VARCHAR(255) NOT NULL'
]);
```

**Drop a Column**

```php
// Removes the "browser" column
TableHandler::alterTable('sample', 'drop', [
    'browser'
]);
```

## 🗑️ Drop a Single Table

```php
use WP_Statistics\Service\Database\Managers\TableHandler;

// Drops the table wp_statistics_sample
TableHandler::dropTable('sample');
```

## 💡 Notes

- **Table Prefixes:** You do not need to manually prefix table names with `wp_` or `wp_statistics_`. Just pass the raw table identifier (e.g., `'sample'`), and the system will handle prefixing automatically.

    - If needed, you can customize the middle prefix segment (`statistics` by default) using the following filter:

    ```php
    /**
     * Filter the prefix segment used between wpdb prefix and table name.
     *
     * @param string $prefix The default 'statistics' (no trailing underscore).
     * @param string $tableName The logical table name.
     */
    $tableNamePrefix = apply_filters('wp_statistics_table_prefix', 'statistics', $tableName);
    ```

- **Schema Format:** Ensure your schema uses proper MySQL syntax. Use `columns` for field definitions and `constraints` for keys and indexes.
- **Transaction-Safe:** All operations (`create`, `alter`, `drop`) are wrapped in transactions. If something fails, changes are rolled back to keep the database consistent.
- **Safe Execution:** Every method includes validation and exception handling. Errors throw a `RuntimeException` with detailed messages for easier debugging.

## 🔗 See Also
- [Class: TransactionHandler](https://github.com/wp-statistics/wp-statistics/wiki/Class:-TransactionHandler)
