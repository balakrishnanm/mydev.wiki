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