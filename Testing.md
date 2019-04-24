# Pytest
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