# Requirements

This package has been tested with **PHP versions 5.6 - 7.0** (basically those that Laravel supports). It has been developed **targeting Laravel 5.x** and tested on Laravel 5.2 and Laravel 5.3. **Laravel 5.4 version is under development**.

# Installation
1)  If you are running **Laravel 6 or above** add this line to `composer.json`:

```
"require": {
    "froiden/laravel-rest-api": "^6.0"
}
```

2)  If you are running **Laravel 5.8 or above but below laravel 6** add this line to `composer.json`:

```
"require": {
    "froiden/laravel-rest-api": "^5.0"
}
```

3) If you are running **Laravel 5.6 or 5.7** add this line to `composer.json`:

```
"require": {
    "froiden/laravel-rest-api": "^4.0"
}
```

4) If you are running **Laravel 5.5** add this line to `composer.json`:

```
"require": {
    "froiden/laravel-rest-api": "^3.0"
}
```

5) If you are running **Laravel 5.4** add this line instead:

```
"require": {
    "froiden/laravel-rest-api": "^2.0"
}
```

6) If you are running **Laravel 5.3** add this line instead:

```
"require": {
    "froiden/laravel-rest-api": "^1.0"
}
```

7) If you are running **Laravel 5.2 or lower**:

```
"require": {
    "froiden/laravel-rest-api": "^0.0"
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

