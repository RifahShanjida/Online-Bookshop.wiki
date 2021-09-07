Unit Test - Unit testing framework


[PHP Unit Test Module](https://phpunit.readthedocs.io/en/9.5/writing-tests-for-phpunit.html)

## Overview

The unittest unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, unittest supports some important concepts in an object-oriented way:

## Test fixture
A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

## Test case
A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. unittest provides a base class, TestCase, which may be used to create new test cases.

## Test suite
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

## Test runner
A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

## Basic Example

The unittest module provides a rich set of tools for constructing and running tests. This section demonstrates that a small subset of the tools suffices to meet the needs of most users.

Here is a short script to test three-string methods:

![](https://user-images.githubusercontent.com/86910379/126937126-c2848e3f-78e6-4f37-8a76-dda3aa4669d8.png)



