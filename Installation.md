## Installation

First, you'll need to install the package via Composer:

```shell
$ composer require cviebrock/eloquent-sluggable:^4.0
```

> **NOTE**: Eloquent-Sluggable uses traits and requires Laravel 5.1 or later,
> so you will need to be running PHP 5.5.9 or higher.

Then, update `config/app.php` by adding an entry for the service provider.

```php
'providers' => [
    // ...
    Cviebrock\EloquentSluggable\ServiceProvider::class,
];
```

Finally, from the command line again, publish the default configuration file:

```shell
php artisan vendor:publish --provider="Cviebrock\EloquentSluggable\ServiceProvider"
```