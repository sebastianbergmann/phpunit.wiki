The PHPUnit development team announces the immediate availability of PHPUnit 5.2.0. This release adds new features and fixes bugs. A detailed list of changes is available [here](https://github.com/sebastianbergmann/phpunit/blob/5.2/ChangeLog-5.2.md).

## New Features

* A test that does not execute the code it wants to test (as expressed using the `@covers` annotation) can now be optionally marked as risky
* A test that performs an assertion on a test double can now be optionally marked as risky
* The `PHPUnit_Framework_TestCase::expectException()`, `PHPUnit_Framework_TestCase::expectExceptionCode()`, `PHPUnit_Framework_TestCase::expectExceptionMessage()`, and `PHPUnit_Framework_TestCase::expectExceptionMessageRegExp()` methods have been added for programmatically setting expectations for exceptions
* The `@requires` annotation now supports PHP extension versions
* The annotations that control the ignoring of code coverage can now be disabled

## Changes

* The `PHPUnit_Framework_TestCase::setExpectedException()` method has been deprecated
* The `checkForUnintentionallyCoveredCode` configuration setting has been deprecated (use `beStrictAboutCoversAnnotation` instead)

## Removed

* The `mapTestClassNameToCoveredClassName` configuration setting has been removed

## Obtaining PHPUnit 5.2

We distribute a [PHP Archive (PHAR)](http://php.net/phar) that contains everything you need in order to use PHPUnit. Simply download it from [here](https://phar.phpunit.de/phpunit-5.2.phar), make it executable, and put it into your `$PATH`, for instance.

Alternatively, you may use Composer to download and install PHPUnit as well as its dependencies.

## Requirements

PHPUnit 5.2 requires PHP 5.6; using the latest version of PHP is highly recommended. The [documentation](https://phpunit.de/manual/5.2/en/installation.html#installation.requirements) has a detailed list of the PHP extensions that are required to use PHPUnit.

## Looking Ahead

The goal of our [[release process|Release Process]] is to deliver new features into the hands of our users every two months. The following releases are currently in development:

* [PHPUnit 5.3](https://github.com/sebastianbergmann/phpunit/milestones/PHPUnit%205.3) is the current beta release series of PHPUnit. It will become stable on April 1, 2016.
* [PHPUnit 5.4](https://github.com/sebastianbergmann/phpunit/milestones/PHPUnit%205.4) is the current alpha release series of PHPUnit. It will become stable on June 3, 2016.

### PHPUnit 6

PHPUnit 6, which is scheduled for February 3, 2017, will no longer support PHP 5. As PHPUnit [follows](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#stable-release) [Semantic Versioning](http://semver.org/spec/v2.0.0.html) the major version number must be incremented when the minimum required version of PHP is increased.

#### Support for PHPUnit 5

Following [our release process](https://github.com/sebastianbergmann/phpunit/wiki/Release-Process#support), PHPUnit 5 will receive bug fixes until February 2, 2018.