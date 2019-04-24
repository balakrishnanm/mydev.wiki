# Pytest
* supports unit testing and integration testing
* pytest gives better error message than unittest.
* very little syntax compared to unittest
* test cases(functions) should start with test_ keyword

# Write test case
sample test cases in pytest,

```
import pytest

from mathcalc.arith.arithmatic_ops import arithmatic

def test_addition_with_two_positive_numbers():
    arith_matic = arithmatic()
    arith_matic.add(10, 20)
    assert 30 == arith_matic.result

def test_division_with_one_positive_number_one_negative_number():
    arith_matic = arithmatic()
    arith_matic.divide(100, 20)
    assert 5.00 == arith_matic.result

def test_division_with_divisor_as_zero():
    arith_matic = arithmatic()
    with pytest.raises(ZeroDivisionError):
        arith_matic.divide(100, 0)
```

# Run pytest
if not installed, install it using pip install
```
$ pip install pytest
```
Then run your test case file,
```
$ python.exe -m pytest .\tests_arithmatic_ops.py -v
```

Sample output 
```
============================= test session starts =============================
platform win32 -- Python 2.7.13, pytest-4.4.1, py-1.8.0, pluggy-0.9.0 -- C:\Python2.7.13\python.exe
cachedir: .pytest_cache
rootdir: C:\dev\pyproject
collected 3 items                                                              

tests_arithmatic_ops.py::test_addition_with_two_positive_numbers PASSED  [ 33%]
tests_arithmatic_ops.py::test_division_with_one_positive_number_one_negative_number PASSED [ 66%]
tests_arithmatic_ops.py::test_division_with_divisor_as_zero PASSED       [100%]

========================== 3 passed in 0.08 seconds ===========================
```

# test case failure scenario

Added below testcase, instead of ZeroDivisionError we kept it as KeyError to see how pytest throws error message,
```
def test_division_with_divisor_as_zero_KeyError():
    arith_matic = arithmatic()
    with pytest.raises(KeyError):
        arith_matic.divide(100, 0)
```

Output : 
```
============================= test session starts =============================
platform win32 -- Python 2.7.13, pytest-4.4.1, py-1.8.0, pluggy-0.9.0 -- C:\Python2.7.13\python.exe
cachedir: .pytest_cache
rootdir: C:\dev\pyproject
collected 4 items                                                              

tests_arithmatic_ops.py::test_addition_with_two_positive_numbers PASSED  [ 25%]
tests_arithmatic_ops.py::test_division_with_one_positive_number_one_negative_number PASSED [ 50%]
tests_arithmatic_ops.py::test_division_with_divisor_as_zero_ZeroDivisionError PASSED [ 75%]
tests_arithmatic_ops.py::test_division_with_divisor_as_zero_KeyError FAILED [100%]

================================== FAILURES ===================================
_________________ test_division_with_divisor_as_zero_KeyError _________________

    def test_division_with_divisor_as_zero_KeyError():
        arith_matic = arithmatic()
        with pytest.raises(KeyError):
>           arith_matic.divide(100, 0)

tests_arithmatic_ops.py:23: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <mathcalc.arith.arithmatic_ops.arithmatic object at 0x00000000060BB160>
a = 100, b = 0

    def divide(self, a, b):
        """Do divide two numbers a & b
    
        :param a: ( Integer ) input number 1
        :param b: ( Integer ) input number 2
    
        :return: result of division
        :rtype: int.
    
        :raises ZeroDivisionError: raised when number gets divided by 0.
        """
        if b == 0:
>           raise ZeroDivisionError("error:input {} tries to get divided by {}".format(a,b))
E           ZeroDivisionError: error:input 100 tries to get divided by 0

..\mathcalc\arith\arithmatic_ops.py:125: ZeroDivisionError
===================== 1 failed, 3 passed in 0.10 seconds ======================
```

# skip test case
it is possible to skip test case using `pytest.skip("comment")`
```
def test_addition_with_two_negative_numbers():
    pytest.skip("WIP")
    arith_matic = arithmatic()
    arith_matic.add(-100, -20)
    assert -110 == arith_matic.result
```

# test fixture
## setup
as like unittest test fixture, pytest also supports test fixture. resources are passed as argument to test case, test runner will request for resource during runtime, resources are created by test fixtures.

```
@pytest.fixture
def arithmatic_obj():
    return arithmatic()

def test_addition_with_two_positive_numbers(arithmatic_obj):
    arithmatic_obj.add(10, 20)
    assert 30 == arithmatic_obj.result
```

## teardown

To add teardown, first define a method in source class( here it is clear()), then addfinalizer() to request, so that teardown happens at test completion stage.
```
@pytest.fixture
def arithmatic_obj(request):
    arith_matic = arithmatic()
    def cleanup_arithmatic():
        arith_matic.clear()
    request.addfinalizer(cleanup_arithmatic)
    return arith_matic

def test_addition_with_two_positive_numbers(arithmatic_obj):
    arithmatic_obj.add(10, 20)
    assert 30 == arithmatic_obj.result
```
source class is in arithmatic_ops.py module, added here clear() method as shown below,
```
class arithmatic(object):
    ...
    ...
    def clear(self):
        """not required for this class, but this for demo
        """
        os.remove("C:\\dev\\test.txt")

```

to see the list of fixtures available with pytest,
```
$ python.exe -m pytest --fixtures
```