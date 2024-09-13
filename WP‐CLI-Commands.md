# WP-CLI Commands for WP Statistics

## Batch Insert Using Bash Script

You can use a bash script to insert multiple records with random data for testing purposes.

Run the following command from the `tools` directory:

```sh
bash bin/dummy.sh {quantity}
```

Replace `{quantity}` with the number of records you wish to insert. For example, to insert 100 records:

```sh
bash bin/dummy.sh 100
```