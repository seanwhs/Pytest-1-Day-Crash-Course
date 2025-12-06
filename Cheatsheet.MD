# 🐍 **Pytest Cheatsheet**

---

## **1️⃣ Installation & Setup**

* Install pytest:

```bash
pip install pytest
```

* Optional: Install coverage plugin:

```bash
pip install pytest-cov
```

* Run all tests:

```bash
pytest
```

* Run with verbosity:

```bash
pytest -v
```

* Run specific test function:

```bash
pytest tests/test_math.py::test_add
```

**Tip:** Pytest automatically discovers tests in files matching `test_*.py` or `*_test.py` and functions starting with `test_`.

---

## **2️⃣ Test Discovery Rules**

* **Test file names:** `test_*.py` or `*_test.py`
* **Test functions:** Must start with `test_`
* **Test classes (optional):** Must start with `Test`
* **Test methods:** Must start with `test_`
* **Nested directories:** Pytest searches recursively

**Example:**

```python
# tests/test_basic.py
def test_add():
    assert 2 + 3 == 5
```

---

## **3️⃣ Assertions & Exception Handling**

| Feature              | Syntax                                               | Notes                                  |
| -------------------- | ---------------------------------------------------- | -------------------------------------- |
| Equality             | `assert a == b`                                      | Most common assertion                  |
| Inequality           | `assert a != b`                                      |                                        |
| Boolean              | `assert condition`                                   | True if condition evaluates to True    |
| Membership           | `assert x in y`                                      | Useful for lists/strings               |
| Exception            | `python with pytest.raises(ZeroDivisionError): 1/0 ` | Context manager for testing exceptions |
| Approximate equality | `assert value == pytest.approx(expected)`            | Useful for floats                      |

**Example – Exception test:**

```python
def divide(a, b):
    return a / b

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

---

## **4️⃣ Fixtures – Setup & Teardown**

Fixtures are reusable objects or setups injected into tests.

* **Basic fixture:**

```python
import pytest

@pytest.fixture
def sample_list():
    return [1,2,3]
```

* **Using fixture in a test:**

```python
def test_sum(sample_list):
    assert sum(sample_list) == 6
```

* **Fixture scope:**

  * `function` – default, runs once per test
  * `class` – runs once per class
  * `module` – runs once per module
  * `session` – runs once per test session

* **Setup & teardown:**

```python
@pytest.fixture
def resource():
    # setup
    res = {"data": [1,2,3]}
    yield res
    # teardown
    res.clear()
```

* **Global fixtures:** Use `conftest.py` for fixtures accessible in all test files without imports.

---

## **5️⃣ Parametrization – Run Tests with Multiple Inputs**

* **Basic parametrization:**

```python
@pytest.mark.parametrize("a,b,expected", [
    (2,3,5),
    (0,0,0),
    (-1,1,0)
])
def test_add(a, b, expected):
    assert a + b == expected
```

* **Combine fixture + parametrize:**

```python
@pytest.fixture
def numbers():
    return [1,2,3]

@pytest.mark.parametrize("extra", [0, 10])
def test_sum(numbers, extra):
    assert sum(numbers) + extra in [6, 16]
```

---

## **6️⃣ Skipping & Expected Failures**

* **Skip test:**

```python
@pytest.mark.skip(reason="Feature not ready")
def test_future_feature():
    pass
```

* **Expected fail:**

```python
@pytest.mark.xfail
def test_known_bug():
    assert 1/0
```

* **Difference:**

  * `skip` → test does not run
  * `xfail` → test runs, failure is expected and won’t break suite

---

## **7️⃣ Running Specific Tests & Filtering**

| Command                                | Description                         |
| -------------------------------------- | ----------------------------------- |
| `pytest -k "add"`                      | Run tests containing 'add' in name  |
| `pytest tests/test_file.py`            | Run tests in a specific file        |
| `pytest tests/test_file.py::test_func` | Run a specific test function        |
| `pytest -m "slow"`                     | Run tests with custom marker `slow` |

**Tip:** Combine markers and `-k` for fine-grained control.

---

## **8️⃣ Test Output Symbols**

| Symbol | Meaning       |
| ------ | ------------- |
| `.`    | Pass          |
| `F`    | Fail          |
| `s`    | Skipped       |
| `x`    | Expected fail |
| `E`    | Error         |

---

## **9️⃣ Advanced Assertions & Features**

* **Floating point comparisons:**

```python
assert 0.1 + 0.2 == pytest.approx(0.3)
```

* **Assert multiple conditions:**

```python
def test_multiple():
    assert 2+2 == 4
    assert "a" in "cat"
```

* **Capturing output:**

```python
def test_print(capsys):
    print("Hello")
    captured = capsys.readouterr()
    assert captured.out == "Hello\n"
```

* **Custom markers:**

```python
@pytest.mark.slow
def test_heavy_task():
    pass
```

Run with:

```bash
pytest -m slow
```

---

## **10️⃣ Coverage with pytest-cov**

* Install:

```bash
pip install pytest-cov
```

* Run coverage:

```bash
pytest --cov=myproject
```

* HTML report:

```bash
pytest --cov=myproject --cov-report=html
```

* Tips: Combine with `--maxfail` or `-k` for selective coverage runs.

---

## **11️⃣ Best Practices**

1. **Keep tests isolated** – no dependencies between tests.
2. **Use fixtures** to remove repetitive setup.
3. **Parametrize** instead of writing multiple similar tests.
4. **Skip or xfail** incomplete or buggy tests instead of commenting them out.
5. **Name tests clearly** – `test_add_negative_numbers`.
6. **Run coverage** frequently to ensure important code paths are tested.
7. **Use `conftest.py`** for shared fixtures.
8. **Write tests for exceptions and edge cases** – not just happy paths.
9. **Use verbose mode (`-v`)** when debugging failures.

---

## **12️⃣ Example Full Suite**

```python
import pytest

@pytest.fixture
def numbers():
    return [1,2,3]

@pytest.mark.parametrize("a,b,expected", [(2,3,5),(0,0,0),(-1,1,0)])
def test_add(a,b,expected):
    assert a+b == expected

def test_sum(numbers):
    assert sum(numbers) == 6

@pytest.mark.skip(reason="Feature not implemented")
def test_future_feature():
    pass

@pytest.mark.xfail
def test_known_bug():
    assert 1/0

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        1/0
```

---

## **13️⃣ Quick Reference – Commands**

| Command                                  | Purpose               |
| ---------------------------------------- | --------------------- |
| `pytest`                                 | Run all tests         |
| `pytest -v`                              | Verbose mode          |
| `pytest -q`                              | Quiet mode            |
| `pytest -k "substring"`                  | Run matching tests    |
| `pytest -m "marker"`                     | Run marked tests      |
| `pytest --maxfail=2`                     | Stop after N failures |
| `pytest --tb=short`                      | Short traceback       |
| `pytest --cov=project`                   | Coverage report       |
| `pytest --cov=project --cov-report=html` | HTML coverage         |

---

This cheatsheet is now **robust, detailed, and “meaty”**, covering **basic, intermediate, and advanced Pytest topics** with **examples, tips, and best practices**.

---

