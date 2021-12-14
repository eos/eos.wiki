All test cases are contained in separate files. This ensures that we do not mix test cases and production code.
When testing code contained in a file ``foo.cc`` or ``foo.py``, the corresponding test cases must be named
``foo_TEST.cc`` or ``foo_TEST.py``.

## C++ test cases (``*_TEST.cc``)

 1. Each test case corresponds to a new class. Assuming you are testing the functionality of the ``eos::Foo`` class, you should name the new class ``FooTest``.
 2. EOS provides a test case framework
     1. Each test case class must inherit from ``TestCase``.
     2. The class ``TestCase`` is available through the ``<test/test.hh>`` header.
 3. Each test case must provide a unique identifier of type ``std::string`` to the ``TestCase`` constructor. This identifier is shown when the test case is run, and helps to identify the offending test case when failing.
 4. Each test case must provide a virtual method ``void run() const``, which contains the test case logic.
 5. Each test case must be instantiated with a named object.

So far, our test case looks as follows:
```C++
// in file eos/something/foo_TEST.cc:
#include <test/test.hh> // see point 2.ii
#include <eos/something/foo.hh>

using namespace test;
using namespace eos;

// see point 1
class FooTest :  
    public TestCase // see point 2.i
{
    public:
        FooTest() :
            TestCase("foo_test") // see point 3
        {
        }

        virtual void run() const // see point 4
        {
            // actual testing is done here.
        }
} foo_test; // see point 5
```

Tests must use the following C++ preprocessor macros to carry out the tests:
 - to force a check failure with a message ``msg``, use ``TEST_CHECK_FAILED(msg);``
 - to check if an expression ``a`` evaluates to true, use ``TEST_CHECK(a);``
 - to check if two expressions ``a`` and ``b`` evaluate to the same result, use ``TEST_CHECK_EQUAL(a, b);``
 - to check if two expressions ``a`` and ``b``, which yield a floating point number, are equal within
   some tolerance ``eps``, use ``TEST_CHECK_NEARLY_EQUAL(a, b, eps);``
 - to check if two expressions ``a`` and ``b``, which yield a floating point number, are equal within
   a two-sided relative error ``eps``, use ``TEST_CHECK_RELATIVE_ERROR(a, b, eps);``

## Python test cases (``*_TEST.py``)

1. Each *test script* corresponds to a *module*.
    - Assuming you want to test the functionality of the module `analysis.py`, you should name the test script `analysis_TEST.py`
    - The script needs to be added to the EOS tests in the `Makefile.am` under `TESTS`.

2. Each *test case* corresponds to a new class that inherits from `unittest.TestCase`.
    - A test case is a series of similar tests that use the same *fixture* and *teardown*, code that is executed before and after every test is run.
    - Assuming you want to validate the error handling of `eos.plot.Plotter.Observable`, you might add a class `plotterObservableExceptions(unittest.TestCase)`.
    - Long, descriptive names are preferable for naming the tests (in contrast to human-used code).

3. Each test of a test case must be defined as a member function of the class with the prefix `test_...(self)`.
    - For a series of tests, it might be sensible to count the cases like `test_arg_kinematics_0(self)`, `test_arg_kinematics_1(self)`, and so on.
    - A string following the function definition can briefly describe what is tested. The string is printed if the test fails. For example

    ```Python3
    def test_arg_kinematics_0(self):
        "Valid argument passed, should not fail"
        
        valid_kinematics = ...
        myTestModule.function(kinematics=valid_kinematics)
    ```

4. Fixture code that should run before or after every test case can be defined in the member functions `setUp(self)` or `tearDown(self)`.

5. To make the script function using a simple call `python3 module_TEST.py`, add the following snippet to the end of the file:

```Python3
if __name__ == '__main__':
    unittest.main(verbosity=5)
```

We use the [python unit test framework](https://docs.python.org/3/library/unittest.html). 
The framework provides many useful methods as member functions of `unittest.TestCase`, which are inherited by the implemented test class.
Refer to the [documentation](https://docs.python.org/3/library/unittest.html#unittest.TestCase) for a complete list.

Common use cases and tools used in a test function include

- Validating a result: `self.assertEqual(actual_output, expected_output)`
- Validating that a method raises an Exception, where the message can be checked against a regular expression:

```Python3
with self.assertRaisesRegex(ValueError, regex_string):
    myTestModule.function(invalidArgument)
```

To run a single python test script without installation, the environment variables can be made available temporarily.
Assuming you are running the command from the top-level directory,

```console
EOS_TESTS_CONSTRAINTS=$PWD/eos/constraints EOS_TESTS_PARAMETERS=$PWD/eos/parameters PYTHONPATH=$PWD/python/.libs/:$PWD/python \
python3 python/eos/module_TEST.py
```