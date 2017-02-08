The PHPUnit development team announces the immediate availability of PHPUnit 4.0.0. This release adds new features, removes existing features, and fixes bugs. A detailed list of changes is available [here](https://github.com/sebastianbergmann/phpunit/blob/4.0/ChangeLog-4.0.md).

## New Release Process

PHPUnit 4.0.0 is the first version of PHPUnit that follows our new [[release process|Release Process]]. It is also the first release of PHPUnit to ship new features since September of 2012 when PHPUnit 3.7 was released. Our goal with the new release process is to deliver new features into the hands of our users every two months.

## New Features

PHPUnit 4.0 introduces many new features. Here is a list of the highlights:

* Support for [HHVM](http://hhvm.com/)
* [Test Proxies](https://github.com/sebastianbergmann/phpunit-mock-objects/issues/132) for more effective integration testing
* [Improvement of `@covers` and addition of `@uses`](https://github.com/sebastianbergmann/php-code-coverage/issues/140) for better code coverage analysis
* Fine grained control over the checks performed in strict mode
* Simplified stubbing of return values using the new [willReturn*()](https://github.com/sebastianbergmann/phpunit-mock-objects/pull/147) syntax
* Support for the `@before`, `@after`, `@beforeClass` and `@afterClass` annotations
* Support for [Patch Coverage](https://github.com/sebastianbergmann/phpcov/issues/1) through `phpcov` command-line tool

## Backwards Compatibility Issues

* The limited support for [stubbing and mocking static methods](http://sebastian-bergmann.de/blog/883-Stubbing-and-Mocking-Static-Methods.html) that was introduced in PHPUnit 3.5 has been removed. This feature only worked when the stubbed or mocked static method was invoked from another method of the same class. We believe that the limited use of this feature did not justify the increased complexity in the test doubles code generator it incurred. We apologize for any inconvenience this removal may cause and encourage refactoring the code under test to not require this feature for testing.
* The `addRiskyTest()` was added to the `PHPUnit_Framework_TestListener` interface. Classes that implement this interface have to implement this new method. This is the reason why PHPStorm 7 is not compatible with PHPUnit 4, for instance.
* The fixes for [#552](https://github.com/sebastianbergmann/phpunit/issues/552), [#573](https://github.com/sebastianbergmann/phpunit/issues/573), and [#582](https://github.com/sebastianbergmann/phpunit/issues/582) required a change to how relative paths are resolved for PHPUnit's XML configuration file. All relative paths in a configuration file are now resolved relative to that
configuration file. When upgrading, you may need to update relative paths for
the following configurations `testSuiteLoaderFile`, `printerFile`, `testsuites/file`, and `testsuites/exclude`.
* [The numeric comparator is no longer invoked when provided with two strings](https://github.com/sebastianbergmann/phpunit/commit/f5df97cda0b25f2b7368395344da095ac529de62).

## Caveats

* The simplified stubbing of return values using the new `willReturn*()` syntax does not work for classes that have a method named `method`

## Obtaining PHPUnit 4.0

We distribute a [PHP Archive (PHAR)](http://php.net/phar) that contains everything you need in order to use PHPUnit. Simply download it from [here](https://phar.phpunit.de/phpunit-4.0.phar), make it executable, and put it into your `$PATH`, for instance.

Alternatively, you may use Composer or the PEAR Installer to download and install PHPUnit as well as its dependencies.

Please note that starting with PHPUnit 4.0.0 the PEAR package of PHPUnit is merely a distribution mechanism for the PHP Archive (PHAR) and that many of PHPUnit's dependencies will no longer be released individually via PEAR. We will eventually stop making releases of PHPUnit available via PEAR altogether.

Please note that using the PEAR installer to update from PHPUnit 3.7 to PHPUnit 4.0 will leave stale source files from previous versions of PHPUnit's dependencies (PHP_CodeCoverage, PHPUnit_MockObject, ...) behind in your PHP environment's PEAR directory. It is advised to uninstall the respective PEAR packages.

## Requirements

PHPUnit 4.0 requires PHP 5.3.3; using the latest version of PHP is highly recommended. The [documentation](http://phpunit.de/manual/4.0/en/installation.html#installation.requirements) has a detailed list of the PHP extensions that are required to use PHPUnit.