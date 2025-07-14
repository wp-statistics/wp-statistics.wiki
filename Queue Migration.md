A FIFO queue that applies database changes in small, bite‑sized migrations. Each step runs in order based on a job index, and execution happens only when triggered by a user with the required permission.

## Add a migration step identifier

```php
protected $migrationSteps = [
    // job index (identifier) => method name
    'v510_update_settings'    => 'updateSettings510',
];
```

Here, the **identifier acts as the job index**, telling the queue which step comes next.

Add a unique **identifier ➜ method** pair to the `$migrationSteps` array.

## Add the migration method

```php
public function updateSettings510() {
    update_option( 'sample_option', 'new‑value' );
}
```

Add this method to your `QueueMigration` class.

> **Note:** The method must be declared `public` so the queue runner can call it.


## Full example

```php
use WP_Statistics\Service\Database\Migrations\Queue\QueueMigration;

class QueueMigration extends BaseMigrationOperation {
    protected array $migrationSteps = [
        'v510_update_settings' => 'updateSettings510',
    ];

    /**
     * Sets or updates the sample_option value.
     */
    public function updateSettings510() {
        update_option( 'sample_option', 'new‑value' );
    }
}
```


## How it works

1. After the migration is triggered, the system starts with the first unfinished step and runs it.  
2. All jobs run inside a `try/catch` block. If a job encounters an error, it is written to the log.  
3. If a step finishes successfully, its identifier is saved in `wp_options` so that **the** step will not run again.  
4. Once all steps are finished, the queue will not run again until the next update or until the plugin is re‑activated.


## Notes

- **Option group**: `wp_statistics_queue_background_process`  
  - `completed_steps` — stores the identifiers of finished steps.  
  - `completed` — boolean flag that marks overall migration status (`true` when all steps are done).
- **Fresh install** — all jobs are automatically marked as complete, so they never run.
