The PHPUnit development team announces the immediate availability of PHPUnit 5.7.0. This release adds new features and fixes bugs. A detailed list of changes is available [here](https://github.com/sebastianbergmann/phpunit/blob/5.7/ChangeLog-5.7.md).

## Obtaining PHPUnit 5.7

We distribute a [PHP Archive (PHAR)](http://php.net/phar) that contains everything you need in order to use PHPUnit. Simply download it from [here](https://phar.phpunit.de/phpunit-5.7.phar), make it executable, and put it into your `$PATH`, for instance.

Alternatively, you may use Composer to download and install PHPUnit as well as its dependencies.

## Requirements

PHPUnit 5.7 requires PHP 5.6; using the latest version of PHP is highly recommended. The [documentation](https://phpunit.de/manual/5.7/en/installation.html#installation.requirements) has a detailed list of the PHP extensions that are required to use PHPUnit.

## Looking Ahead

The goal of our [[release process|Release Process]] is to deliver new features into the hands of our users every two months. The next release with new features will be [PHPUnit 6.0](https://github.com/sebastianbergmann/phpunit/milestones/PHPUnit%206.0). It is currently in development and will become stable on February 3, 2017.

PHPUnit 6 will no longer support PHP 5. There will also be quite a few, potentially breaking, changes that you can read about [here](https://github.com/sebastianbergmann/phpunit/blob/master/ChangeLog-6.0.md).

### Support for PHPUnit 5

Following [our release process](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#support), PHPUnit 5.7 will receive bug fixes until February 2, 2018.

### Support for PHPUnit 4.8

Following [our release process](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#support), PHPUnit 4.8 will receive bug fixes until February, 3 2017.

If you use Chef, Puppet, or a similar tool to download and install a PHPUnit 4.8 PHP archive (PHAR) then please change the URL from `https://phar.phpunit.de/phpunit-old.phar` to `https://phar.phpunit.de/phpunit-4.8.phar`. The URL `https://phar.phpunit.de/phpunit-old.phar` will not be offered in the future anymore. It will continue to work for now and it will always redirect to the latest version of PHPUnit 4.8.
