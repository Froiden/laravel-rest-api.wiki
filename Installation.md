# Requirements

This package has been tested with **PHP versions 5.5 - 7.0** (basically those that Laravel supports). It has been developed **targeting Laravel 5.x** and tested on Laravel 5.2 and Laravel 5.3.

# Installation

1)  Add this line to your composer.json, if you are running **Laravel 5.2 or lower**:

```
"require": {
    "froiden/laravel-rest-api": "dev-master"
}
```

If you are running **Laravel 5.3,** add this line instead:

```
"require": {
    "froiden/laravel-rest-api": "dev-laravel5.3"
}
```

2) Run `composer update`

3) Add service provider and facade alias in `app.php`

```PHP
'providers' => [
    ...
    \Froiden\RestAPI\Providers\ApiServiceProvider::class
    ...
];

'alias' => [
    ...
    "ApiRoute" => \Froiden\RestAPI\Facades\ApiRoute::class
    ...
];
```

