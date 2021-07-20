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

## Python test cases (``*_TEST.py``)