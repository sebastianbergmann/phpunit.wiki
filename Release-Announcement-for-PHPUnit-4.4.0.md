The PHPUnit development team announces the immediate availability of PHPUnit 4.4.0. This release adds new features and fixes bugs. A detailed list of changes is available [here](https://github.com/sebastianbergmann/phpunit/blob/4.4/ChangeLog-4.4.md).

## New Features

* Added the `assertArraySubset()` assertion

## Notable Changes

* The [global-state](https://github.com/sebastianbergmann/global-state) component is now used for the backup/restore of global state before/after test execution

## Obtaining PHPUnit 4.4

We distribute a [PHP Archive (PHAR)](http://php.net/phar) that contains everything you need in order to use PHPUnit. Simply download it from [here](https://phar.phpunit.de/phpunit-4.4.phar), make it executable, and put it into your `$PATH`, for instance.

Alternatively, you may use Composer to download and install PHPUnit as well as its dependencies. 
[[Please note that we no longer support the PEAR installation method.|End of Life for PEAR Installation Method]]

## Requirements

PHPUnit 4.4 requires PHP 5.3.3; using the latest version of PHP is highly recommended. The [documentation](http://phpunit.de/manual/4.4/en/installation.html#installation.requirements) has a detailed list of the PHP extensions that are required to use PHPUnit.

## Looking Ahead

The goal of our [[release process|Release Process]] is to deliver new features into the hands of our users every two months. The following releases are currently in development:

* [PHPUnit 4.5](https://github.com/sebastianbergmann/phpunit/milestones/PHPUnit%204.5) is the current beta release series of PHPUnit. It will become stable on February 6, 2015.
* [PHPUnit 4.6](https://github.com/sebastianbergmann/phpunit/milestones/PHPUnit%204.6) is the current alpha release series of PHPUnit. It will go into beta on February 6, 2015.