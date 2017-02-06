The PHPUnit development team announces the immediate availability of PHPUnit 6.0.0. This release adds new features, changes and removes existing features, and fixes bugs. A detailed list of changes is available [here](https://github.com/sebastianbergmann/phpunit/blob/6.0/ChangeLog-6.0.md).

## Dropping support for PHP 5.6

According to [our release process](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#php-version-requirement), PHPUnit must be compatible with all versions of PHP that are actively supported by the PHP project.

Active support for PHP 5.6 ended on December 31, 2016. The only [actively supported versions of PHP](http://php.net/supported-versions.php) as of February, 3 2017 are PHP 7.0 and PHP 7.1.

## Obtaining PHPUnit 6.0

We distribute a [PHP Archive (PHAR)](http://php.net/phar) that contains everything you need in order to use PHPUnit. Simply download it from [here](https://phar.phpunit.de/phpunit.phar), make it executable, and put it into your `$PATH`, for instance.

Alternatively, you may use Composer to download and install PHPUnit as well as its dependencies.

## Requirements

PHPUnit 6.0 requires PHP 7.0; using the latest version of PHP is highly recommended. The [documentation](https://phpunit.de/manual/6.0/en/installation.html#installation.requirements) has a detailed list of the PHP extensions that are required to use PHPUnit.

## Support for PHPUnit 5.7

Following [our release process](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#support), PHPUnit 5.7 will receive bug fixes until February 2, 2018.

## End of Life for PHPUnit 4.8

Following [our release process](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#support), PHPUnit 4.8 has reached End of Life as of February, 3 2017 and will no longer receive bug fixes.

If you use Chef, Puppet, or a similar tool to download and install a PHPUnit 4.8 PHP archive (PHAR) then please change the URL from `https://phar.phpunit.de/phpunit-old.phar` to `https://phar.phpunit.de/phpunit-4.8.phar`. The URL `https://phar.phpunit.de/phpunit-old.phar` will not be offered in the future anymore. It will continue to work for now and it will always redirect to the latest version of PHPUnit 4.8.

## Looking Ahead

The goal of our [[release process|Release Process]] is to deliver new features into the hands of our users every two months. The next release with new features will be [PHPUnit 6.1](https://github.com/sebastianbergmann/phpunit/milestones/PHPUnit%206.1). It is currently in development and will become stable on April 7, 2017.

### PHPUnit 7

PHPUnit 7, which is scheduled for February 2, 2018, will no longer support PHP 7.0.

#### Support for PHPUnit 6

Following [our release process](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#support), PHPUnit 6 will receive bug fixes until February 8, 2019.