For development purposes, include the following commands to require Mozart globally, install dependencies with Composer and NPM, and run Gulp tasks:

### Composer
```bash
composer global require coenjacobs/mozart
composer install
```

### NPM
```bash
npm install
```

### Gulp
```bash
gulp
```

By adding these commands to your development setup, you ensure that Mozart is available globally, all necessary dependencies are installed, and Gulp tasks are executed to manage assets efficiently.

### Batch Insert Using Bash Script

You can use a bash script to insert multiple records with random data. Place the script in the `tools` directory:

```sh
bash bin/dummy.sh {quantity}
