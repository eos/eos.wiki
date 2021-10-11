Errors are sometimes more subtle than expected. Here are a few hints to debug the test cases.

## Run a single test

First of all, be aware that you can run one specific test in EOS using the following command
```sh
make -j -C *directory* check VERBOSE=1 TESTS=*name*_TEST
```
where `*name*` and `*directory*` are the name and the directory of your failing test respectively.
E.g.
```sh
make -j -C eos/utils/ check-TESTS VERBOSE=1 TESTS=qualified-name_TEST
```
For the tests in `eos/`, `check-TESTS` needs to be used:
```sh
make -j -C eos/ check-TESTS VERBOSE=1 TESTS=observable_TEST
```

## Print error messages

If you already know in which file your error stays, printing messages and values may allow you to understand the issue. To do so, add manual print statement as follows in the code:
```C++
std::cerr << "Some useful value: " << value << std::endl;
```

## The GNU Debugger (GBD)

GDB allows you to run the problematic test step by step, to add breakpoints, print values, etc... To run it, apply the following steps:

 1. Open your `*_TEST` bash script (not the .cc, the auto-generated _TEST) with a text editor and modify the line that starts with `exec ` by inserting ` gdb --args` after `exec`. Instead of running the test, the script will now run the debugger on the test file.

 2. To run this modified script you need to have the correct environment. Open the `Makefile.am` file in the directory of your test and search for the `AM_TESTS_ENVIRONMENT`. You should find one or several `export` statements. Since they depend on the `$(top_srcdir)` variable, start by defining it in your terminal with
```
alias top_srcdir="echo ."
```
You can now copy the `export` statements and evaluate them in your terminal.

 3. Run the test by executing the `_TEST` file in your terminal e.g.
```
./eos/utils/expression-parser_TEST
```

 4. You can now use the gdb commands to debug your issue:

  * `run` should reproduce your problem;
  * `breakpoint file:line` sets a breakpoint in the execution of the code;
  * values of the variables can be displayed with `display`
  * all the instructions previously ran can be displayed with `backtrace`
