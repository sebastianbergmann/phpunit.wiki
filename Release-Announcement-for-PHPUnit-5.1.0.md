The PHPUnit development team announces the immediate availability of PHPUnit 5.1.0. This release adds new features, removes existing features, and fixes bugs. A detailed list of changes is available [here](https://github.com/sebastianbergmann/phpunit/blob/5.1/ChangeLog-5.1.md).

## New Features

* Added support for the `--CLEAN--` and `--EXPECTREGEX--` sections for PHPT test cases

## Changes

* `setUpBeforeClass()` is now invoked after all methods annotated with `@beforeClass`
* `setUp()` is now invoked after all methods annotated with `@before`
* Warnings such as `No tests found in class "Test"` are now properly implemented

## Obtaining PHPUnit 5.1

We distribute a [PHP Archive (PHAR)](http://php.net/phar) that contains everything you need in order to use PHPUnit. Simply download it from [here](https://phar.phpunit.de/phpunit.phar), make it executable, and put it into your `$PATH`, for instance.

Alternatively, you may use Composer to download and install PHPUnit as well as its dependencies.

## Requirements

PHPUnit 5.1 requires PHP 5.6; using the latest version of PHP is highly recommended. The [documentation](https://phpunit.de/manual/5.1/en/installation.html#installation.requirements) has a detailed list of the PHP extensions that are required to use PHPUnit.

## Looking Ahead

The goal of our [[release process|Release Process]] is to deliver new features into the hands of our users every two months. The following releases are currently in development:

* [PHPUnit 5.2](https://github.com/sebastianbergmann/phpunit/milestones/PHPUnit%205.2) is the current beta release series of PHPUnit. It will become stable on February 4, 2016.
* [PHPUnit 5.3](https://github.com/sebastianbergmann/phpunit/milestones/PHPUnit%205.3) is the current alpha release series of PHPUnit. It will become stable on April 1, 2016.

### PHPUnit 6

PHPUnit 6, which is scheduled for August 5, 2016, will no longer support PHP 5. As PHPUnit [follows](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#stable-release) [Semantic Versioning](http://semver.org/spec/v2.0.0.html) the major version number must be incremented when the minimum required version of PHP is increased.

#### Support for PHPUnit 5

Following [our release process](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#support), PHPUnit 5 will receive bug fixes until August 4, 2017.