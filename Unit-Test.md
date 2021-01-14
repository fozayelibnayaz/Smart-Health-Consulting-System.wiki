# Unit Test

# Overview:
PHPUnit is a framework independent library for unit testing PHP. Unit testing is a method by which small units of code are tested against expected results. Traditional testing tests an app as a whole meaning that individual components rarely get tested alone. To verify PHPUnit has been installed type phpunit.
***

### Install PHPUnit:
PHPUnit 6.5 requires PHP 7; using the latest version of PHP is highly recommended.
PHPUnit requires the dom and json extensions, which are normally enabled by default.
PHPUnit also requires the pcre, reflection, and spl extensions. These standard extensions are enabled by default and cannot be disabled without patching PHP's build system and/or C sources.
The code coverage report feature requires the Xdebug (2.5.0 or later) and tokenizer extensions. Generating XML reports requires the xmlwriter extension.

Installing PHPUnit with Composer
We can easily add PHPUnit in our project using Composer:
composer require --dev phpunit/phpunit ^8
To make sure we have PHPUnit in our project we can use this:
./vendor/bin/phpunit --version

## Adding an XML configuration file
There are a lot of command-line options to execute a test with customized features, but if you want to customize a lot of default behaviors then adding an XML config file can be helpful.
***

### This is an example of a XML file named phpunit.xml in the root directory of the project. Then we should add relevant XML tags to customize the tests.

`<?xml version="1.0" encoding="UTF-8"?>

	    <phpunit bootstrap = "vendor/autoload.php"
	    backupGlobals               = "false"
	    backupStaticAttributes      = "false"
	    colors                      = "true"
	    convertErrorsToExceptions   = "true"
	    convertNoticesToExceptions  = "true"
	    convertWarningsToExceptions = "true"
	    processIsolation            = "false"
	    stopOnFailure               = "false"
	    syntaxCheck                 = "false">
	

	    <testsuites>
	        <testsuite name="Project Test Suite">
	            <directory>tests</directory>
	        </testsuite>
	    </testsuites>
	

	    <filter>
	        <whitelist>
	            <directory suffix=".php">src/</directory>
	        </whitelist>
	    </filter>
	

	    <php>
	        <env name="APP_ENV" value="testing"/>
	    </php>
	

	</phpunit>`
 
## The Command-Line Test Runner
The PHPUnit command-line test runner can be invoked through the phpunit command. The following code shows how to run tests with the PHPUnit command-line test runner:

$ phpunit ArrayTest

PHPUnit 9.5.0 by Sebastian Bergmann and contributors.

..

Time: 0 seconds

OK (2 tests, 2 assertions)


