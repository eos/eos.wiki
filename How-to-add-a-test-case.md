All test cases are contained in separate files. This ensures that we do not mix test cases and production code.
When testing code contained in a file ``foo.cc`` or ``foo.py``, the corresponding test cases must be named
``foo_TEST.cc`` or ``foo_TEST.py``.

## C++ test cases (``*_TEST.cc``)

 1. Each test case corresponds to a new class. Assuming you are testing the functionality of the ``eos::Foo`` class, you should name the new class ``FooTest``.
 2. EOS provides a test case framework
     1. Each test case class must inherit from ``TestCase``.
     2. The class ``TestCase`` is available through the ``<test/test.hh>`` header.
 3. Each test case must provide a unique identifier of type ``std::string`` to the ``TestCase`` constructor. This identified is shown when the test case is run, and helps to identify the offending test case when failing.
 4. Each test case must provide a virtual method ``void run() const``, which contains the test case logic.

So far, out test case looks as follows:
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
};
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