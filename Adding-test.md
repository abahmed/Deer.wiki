# Adding tests

You can create test cases of a specific feature or piece of code through adding unit tests. In Deer project, we use a third-party library for testing and it's called Google Test(Gtest).


Currently, we use a python script to generate a template for new test case to allow you work on test case easily.
You just need to run this command `python make.py new-test TEST_NAME`.


## What does this command do?
It will create a new folder in `test` directory and it's name will start with **test_** and it will also generate a cpp file with the name of the folder as a start to write your tests and generates proper configuration for building and linking this test. 
 