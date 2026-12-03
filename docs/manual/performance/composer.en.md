---
title: Composer
description: Composer usage in your production environment.
---

If you use Composer directly on the command line, always use these options in production:

- `--optimize-autoloader` generates a class map so Composer can find PHP classes without searching the file system.
  This reduces autoloading overhead on every request. See
  [Composer's documentation](https://getcomposer.org/doc/articles/autoloader-optimization.md).
- `--no-dev` skips development dependencies from `require-dev` and excludes `autoload-dev` rules, keeping unnecessary
  development tools out of your production installation.
- `--prefer-dist` prefers package archives over source checkouts, making installation faster. The Contao Manager sets
  the equivalent `preferred-install: dist` configuration.

The Contao Manager applies these options automatically. Here are a few examples:

To install the versions recorded in `composer.lock`:

```bash
composer install --optimize-autoloader --no-dev --prefer-dist
```

Use the same options when updating all dependencies:

```bash
composer update --optimize-autoloader --no-dev --prefer-dist
```

Or when installing or uninstalling a package:

```bash
# Add an extension
composer require vendor/package --optimize-autoloader --no-dev --prefer-dist

# Remove an extension
composer remove vendor/package --optimize-autoloader --no-dev --prefer-dist
```

To rebuild only the autoloader, use `--optimize` instead of `--optimize-autoloader`:

```bash
composer dump-autoload --no-dev --optimize
```

{{% notice "note" %}}
Most of the time, Composer isn't available globally on your live hosting. You can instead
[download the `composer.phar`](https://getcomposer.org/download/latest-stable/composer.phar) manually and put it into your user's
home directory, for example. You could then run Composer via `php ~/composer.phar`.
{{% /notice %}}

{{% notice "warning" %}}
Make sure to use the correct PHP version when running the `composer` commands. If the globally available `php` version
is not the same as your website's PHP version, you need to instead use the correct PHP binary manually, e.g.:

```bash
/usr/bin/php8.5 ~/composer.phar update --optimize-autoloader --no-dev --prefer-dist
```
{{% /notice %}}

{{% notice "tip" %}}
Instead of downloading Composer separately, you can also invoke Composer via the `contao-manager.phar.php`, if you are
using the Contao Manager otherwise. Execute the following within the installation directory of your Contao instance to
update all packages, for example:

```bash
/usr/bin/php8.5 public/contao-manager.phar.php composer update --optimize-autoloader --no-dev --prefer-dist
```
{{% /notice %}}
