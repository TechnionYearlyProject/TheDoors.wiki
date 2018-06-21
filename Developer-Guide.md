Here we'll describe what needs to be known in order to build upon our project:

## Prerequisites
1. Python.
2. Mongodb (version 3.4).
3. Git client.
4. Github account.


## First steps
You first need to fork our project, by forking https://github.com/TechnionYearlyProject/TheDoors

Then follow the installation instructions given in the "Installation Instructions" page in order to install all the dependencies of the project (skip the clone step).

## Backend Development

All of our backend code is in the "models" directory.

## Frontend Development


##  Tests
Tests should be written under the "tests" directory, where each test name (that is, each test function name) needs to be prefixed with "test_" since we're working with pytest and it's a requirement of this test suite.

You can run tests with the following command (run a specific module):

     pytest test_backend.py

Or the following (run all tests in a directory):

     pytest tests/
