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

## WP Statistics CLI

The `WP_Statistics\CLI\CLI` class provides command-line interface commands for interacting with the WP Statistics plugin. It allows managing visitors, online users, recording hits, and creating necessary database tables.

### Commands
#### Displays a summary of site statistics.

```
wp statistics summary (alias: overview)
```

**Options:**

* `--format=<format>`: Output format. Available options: `table` (default), `csv`, `json`, `count`, `yaml`.

**Description:**
Shows the number of users currently online and visitors/hits summary over various periods, excluding some predefined ranges (last week, last month, etc.).

#### Displays a list of users currently online.

```
wp statistics online
```

**Options:**

* `--number=<number>`: Number of users to show (default: 15).
* `--format=<format>`: Output format. Options: `table` (default), `csv`, `json`, `count`, `yaml`.

**Description:**
Shows online users with details such as IP address, browser, session duration, referrer, last page visited, user ID, and country.

#### Displays a list of recent visitors.

```
wp statistics visitors (alias: visitor)
```

**Options:**

* `--number=<number>`: Number of visitors to show (default: 15).
* `--format=<format>`: Output format. Options: `table` (default), `csv`, `json`, `count`, `yaml`.

**Description:**
Lists visitors including their IP address, last view, browser, referrer, operating system, user ID, and country.

#### Creates all WP Statistics database tables if they do not already exist.

```
wp statistics create_tables
```

**Description:**
Useful for setting up a fresh installation or ensuring that all required tables are present.

#### Records a hit (visit) for a specific URL, user, or request.

```
wp statistics record
```

**Options:**

* `--ip=<ip>`: Visitor IP address.
* `--user_agent=<user_agent>`: Visitor browser user agent.
* `--referrer=<referrer>`: Referring URL.
* `--user_id=<user_id>`: WordPress user ID.
* `--request_uri=<request_uri>`: URL being visited.
* `--resource_type=<resource_type>`: Page type (e.g., post, page, archive). Defaults to post.
* `--resource_id=<resource_id>`: Page or post ID. Defaults to 1.

**Description:**
Simulates a visitor hit in the statistics system. This command overrides server variables ($_SERVER) for IP, user agent, referrer, request URI, and user ID, then records a hit using WP Statistics.

Note: If the dummy data does not contain the full record, please remove the / at the beginning of the request URI. For example: use "sample-page/" instead of "/sample-page/".

**Errors:**
Throws an error if the visitor matches exclusion rules.