```php
<?php

require 'vendor/autoload.php';

use Lavoiesl\PhpBenchmark\Benchmark;
use xKerman\Restricted;

$data = serialize([null, "key" => false, 3 => -5.6, "loooooooooooooooooooooooong", ["nested", ["array"]]]);
$benchmark = new Benchmark();
$benchmark->setCount(10000);

$benchmark->add('built-in', function () use ($data) { return \unserialize($data); });
$benchmark->add('restricted-unserialize', function () use ($data) { return Restricted\unserialize($data); });

$benchmark->run();
```