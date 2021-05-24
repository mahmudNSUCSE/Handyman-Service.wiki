# PHPunit – Unit Testing Framework

The Documentation of the PHPUnit is in the following link:

[PHPUnit Documentation](https://phpunit.readthedocs.io/en/9.5/)


## Overview:
PHPUnit is a framework independent library for unit testing PHP. Unit testing is a method by which small units of code are tested against expected results. Traditional testing tests an app as a whole meaning that individual components rarely get tested alone. This can result in errors going undetected for a long time and it can be difficult to isolate the cause of a specific bug within the code.
With unit testing we test each component of the code individually. All components can be tested at least once. A major advantage of this approach is that it becomes easier to detect bugs early on. The small scope means it is easier to track down the cause of bugs when they occur.
The PHPUnit supports the following concepts:

## The Command-Line Test Runner
The PHPUnit command-line test runner can be invoked through the phpunit command. The following code shows how to run tests with the PHPUnit command-line test runner:

> `$ phpunit ArrayTest`

> `PHPUnit 9.5.0 by Sebastian Bergmann and contributors.`
> `..`

> `Time: 0 seconds`

> `OK (2 tests, 2 assertions)`

## Fixtures

One of the most time-consuming parts of writing tests is writing the code to set the world up in a known state and then return it to its original state when the test is complete. This known state is called the fixture of the test.
PHPUnit supports sharing the setup code. Before a test method is run, a template method called setUp() is invoked. setUp() is where you create the objects against which you will test. Once the test method has finished running, whether it succeeded or failed, another template method called tearDown() is invoked. tearDown() is where you clean up the objects against which you tested.

![stackTest_Snippet](https://github.com/mahmudNSUCSE/Handyman-Service/blob/8e9c90d547ab616cdda20dbe6895a579ede629c1/Wiki_images/Code%20Snippet/stackTest.jpg)

## Test case
A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. unittest provides a base class, TestCase, which may be used to create new test cases.
Below is a test case to check the user through the correct verification:

![userTest](https://github.com/mahmudNSUCSE/Handyman-Service/blob/f3d28482c989fe98c9b7a4215938dbbb44694dbf/Wiki_images/Code%20Snippet/UserTest.jpg)

## Test suite
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.


## Test runner
A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

## How to run the test cases:
This was done on the Microsoft Visual Studio code.
1. * Run with (Cmd+Shift+P on OSX or Ctrl+Shift+P on Windows and Linux) and execute the PHPUnit Test command.
1. * Test a function: Place cursor on a function and run.
1. * Test a class: Place cursor on class name and run.
1. * Pick test from a list: Place cursor anywhere in class except on class name or on a function and run.
1. * Test everything according to --configuration: Close editor window and run.
1. * Test everything in a directory: Open a file in the directory to test and run the PHPUnit Test Directory command
1. * Rerun last Test: Run the PHPUnit Rerun Last Test command













