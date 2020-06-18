# Installation

1. Download [Composer](https://getcomposer.org/doc/00-intro.md) or update `composer self-update`.
2. Clone this repository:

```
git clone https://github.com/jeanbez/io-500-webpage.git
```

3. Open the cloned repository and run `php composer.phar install`.

If Composer is installed globally, run

```bash
composer install
```

You can now either use your machine's webserver (e.g. Apache) to view the website, or start up the built-in webserver with:

```bash
bin/cake server -p 8765
```

Then visit `http://localhost:8765` to see the page.

# Configuration

Read and edit the environment specific `config/app_local.php` and setup the `'Datasources'` and any other configuration relevant for your application. Other environment agnostic settings can be changed in `config/app.php`.
