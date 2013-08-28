# Laravel 4

``` php
<?php
$kernel = \AspectMock\Kernel::getInstance();
$kernel->init([
    'debug' => true,
    'cacheDir' => '/tmp/l4-sample',
    'includePaths' => [__DIR__.'/../vendor/laravel', __DIR__.'/../app'],
    'excludePaths' => [__DIR__]
]);

?>
```
[Repo](https://github.com/Codeception/sample-l4-app)

# Yii2

``` php
define('YII_ENV', 'test');

$kernel = AspectMock\Kernel::getInstance();
$kernel->init([
    'debug' => true,
    'includePaths' => [__DIR__.'/../common'],
]);
$kernel->loadFile(__DIR__ . '/../vendor/yiisoft/yii2/yii/Yii.php');
```
[Repo](https://github.com/DavertMik/Yii2-AspectMock)

# Yii

``` php
<?php
$kernel->init([
    'debug' => false,
    'includePaths' => [
        __DIR__ . '/../'
    ],
    'appDir' => __DIR__ . '/../',
    'excludePaths' => [
        __DIR__ . '/../config',
        __DIR__ . '/../vendor/codeception/aspect-mock',
        __DIR__ . '/../runtime',
        __DIR__ . '/../vendor/yiisoft/yii/framework/base/CComponent.php',
    ],
]);
?>
```

[via @zvirusz](https://gist.github.com/zvirusz/6220014)