# 🐍 Quiz

**Instructions:**

* Total Questions: 55
* Time: 60–90 minutes
* Answer all questions. Coding questions may be done in Python or Django projects.
* Use the answer key for self-assessment or instructor evaluation.

---

## **Section A – Basic Pytest Concepts (Easy, 10 Questions)**

**Q1.** Which of the following is true about pytest?
A) Requires test classes
B) Recognizes functions prefixed with `test_`
C) Does not support fixtures
D) Can only test Python scripts, not Django

**Answer:** B – Pytest identifies functions starting with `test_`.

---

**Q2.** True or False: Pytest requires importing a TestCase class.

**Answer:** False – Pytest allows simple test functions without inheritance.

---

**Q3.** Which command runs pytest in verbose mode?
A) `pytest -q`
B) `pytest -v`
C) `pytest --run`
D) `python test.py`

**Answer:** B – `-v` increases verbosity and shows detailed test results.

---

**Q4.** Match the symbols with their meanings in pytest output:

* `.`
* `F`
* `s`

**Answer:**

* `.` → test passed
* `F` → test failed
* `s` → test skipped

---

**Q5.** What is the difference between `assert a == b` and `print(a == b)` in tests?

**Answer:** Assertions actively validate correctness and fail the test if the condition is false, while `print()` only outputs information without affecting test results.

---

**Q6.** True or False: Test functions can take arguments if they are fixtures.

**Answer:** True – Fixtures are automatically injected into test functions as arguments.

---

**Q7.** Write a simple pytest test for a function `multiply(a,b)` that returns 6 when inputs are 2 and 3.

**Answer:**

```python
def multiply(a,b):
    return a*b

def test_multiply():
    assert multiply(2,3) == 6
```

---

**Q8.** Which of these is NOT a valid pytest assertion?
A) `assert x == y`
B) `assert x > y`
C) `assert x`
D) `check(x == y)`

**Answer:** D – `check()` is not a valid pytest function.

---

**Q9.** True or False: Pytest requires a separate configuration file to run.

**Answer:** False – Pytest works out-of-the-box without config.

---

**Q10.** What is the default directory pytest searches for tests?

**Answer:** Current directory and subdirectories; files must start with `test_` or end with `_test.py`.

---

## **Section B – Fixtures & Parametrization (Intermediate, 10 Questions)**

**Q11.** Define a fixture called `sample_list` that returns `[1, 2, 3, 4]`.

**Answer:**

```python
import pytest

@pytest.fixture
def sample_list():
    return [1,2,3,4]
```

---

**Q12.** Explain fixture scope in pytest and list four types.

**Answer:** Fixture scope determines how often the fixture runs:

* `function` → once per test function (default)
* `class` → once per test class
* `module` → once per module
* `session` → once per test session

---

**Q13.** True or False: Fixtures can be combined with parametrized tests.

**Answer:** True

---

**Q14.** Parametrize a test for `add(a,b)` for the following inputs and expected outputs: `(2,3,5)`, `(0,0,0)`, `(-1,1,0)`.

**Answer:**

```python
import pytest

@pytest.mark.parametrize("a,b,expected", [(2,3,5),(0,0,0),(-1,1,0)])
def test_add(a,b,expected):
    assert a+b == expected
```

---

**Q15.** Which of these is a valid fixture usage?
A) `def test_list(sample_list)`
B) `def test_list(): sample_list`
C) `def sample_list(): return [1,2,3]`
D) `@pytest.use(sample_list)`

**Answer:** A – Fixtures are passed as function arguments.

---

**Q16.** Explain the advantage of using fixtures over direct object creation in tests.

**Answer:** Fixtures reduce repetitive setup code, improve readability, and make tests maintainable.

---

**Q17.** True or False: A fixture with `module` scope runs before each test function in the module.

**Answer:** False – It runs once per module, not per function.

---

**Q18.** How do you skip a test using a fixture?

**Answer:**

```python
@pytest.mark.skip(reason="Not implemented yet")
def test_feature():
    pass
```

---

**Q19.** What is the purpose of `@pytest.mark.parametrize`?

**Answer:** It allows running a single test function with multiple sets of inputs and expected outputs.

---

**Q20.** Create a fixture `user_profile` returning a dictionary with keys `username`, `email`. Write a test asserting that the email contains `"@"`.

**Answer:**

```python
import pytest

@pytest.fixture
def user_profile():
    return {"username":"alice","email":"alice@example.com"}

def test_email(user_profile):
    assert "@" in user_profile["email"]
```

---

## **Section C – Exception Handling (5 Questions)**

**Q21.** How do you test that `divide(a,b)` raises a `ZeroDivisionError`?

**Answer:**

```python
import pytest

def test_divide_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1,0)
```

---

**Q22.** True or False: Exception tests are only for debugging, not production code.

**Answer:** False – Exception tests validate behavior in real scenarios.

---

**Q23.** What happens if an exception is not raised when expected?

**Answer:** Pytest fails the test, indicating a bug or incorrect expectation.

---

**Q24.** Write a test for a function `sqrt(x)` that raises `ValueError` for negative input.

**Answer:**

```python
import pytest
import math

def test_sqrt_negative():
    with pytest.raises(ValueError):
        math.sqrt(-1)
```

---

**Q25.** True or False: `pytest.raises` can be used as a context manager or decorator.

**Answer:** True

---

## **Section D – Django Model Tests (Intermediate, 10 Questions)**

**Q26.** What decorator is required to access the database in pytest-Django tests?

**Answer:** `@pytest.mark.django_db`

---

**Q27.** True or False: Django models can be tested without accessing the database.

**Answer:** False – To test model creation, queries, or relationships, database access is required.

---

**Q28.** Write a test for a Django model `Item` asserting that creating an item increases `Item.objects.count()` by 1.

**Answer:**

```python
@pytest.mark.django_db
def test_item_creation():
    count_before = Item.objects.count()
    Item.objects.create(name="Apple", price=0.99)
    assert Item.objects.count() == count_before + 1
```

---

**Q29.** Explain why using `@pytest.mark.django_db` is important for model tests.

**Answer:** It allows test functions to safely access and modify the database; without it, tests would fail due to database access restrictions.

---

**Q30.** True or False: Model tests should verify field values and relationships.

**Answer:** True

---

**Q31.** Create a test for an `Order` model with a ForeignKey to `Item` asserting the relationship is valid.

**Answer:**

```python
@pytest.mark.django_db
def test_order_item_relationship():
    item = Item.objects.create(name="Banana", price=1.0)
    order = Order.objects.create(item=item, quantity=3)
    assert order.item.name == "Banana"
    assert order.quantity == 3
```

---

**Q32.** True or False: You can use pytest fixtures to create reusable model instances.

**Answer:** True

---

**Q33.** Fill in the blank: In pytest-Django, the `client` fixture is used to test ______.

**Answer:** HTTP views and endpoints

---

**Q34.** Write a test using `client` to check that the homepage returns status code 200.

**Answer:**

```python
@pytest.mark.django_db
def test_homepage(client):
    url = reverse("home")
    response = client.get(url)
    assert response.status_code == 200
```

---

**Q35.** True or False: Testing views is not necessary if models are tested.

**Answer:** False – Views and endpoints may contain business logic and need separate tests.

---

## **Section E – Views, APIs & Advanced Features (10 Questions)**

**Q36.** How do you skip a test that is not yet implemented?

**Answer:**

```python
@pytest.mark.skip(reason="Not implemented yet")
def test_future_feature(): pass
```

---

**Q37.** What does `@pytest.mark.xfail` do?

**Answer:** Marks a test as expected to fail; the test suite will not fail if it does fail.

---

**Q38.** True or False: pytest-cov measures test coverage.

**Answer:** True

---

**Q39.** Name two ways to run pytest for coverage reporting.

**Answer:**

1. `pytest --cov=project_name`
2. `pytest --cov=project_name --cov-report=html`

---

**Q40.** Explain the difference between `skip` and `xfail`.

**Answer:**

* `skip` → test is skipped entirely.
* `xfail` → test is expected to fail; it still runs, but failure doesn’t break the suite.

---

**Q41.** Why should shared fixtures be placed in `conftest.py`?

**Answer:** So they are globally available to multiple test modules without importing.

---

**Q42.** True or False: Parametrized tests improve code coverage.

**Answer:** True – They allow multiple inputs to be tested with a single function.

---

**Q43.** Write a parametrized test for `subtract(a,b)` with cases `(5,3,2)`, `(2,2,0)`, `(0,1,-1)`.

**Answer:**

```python
@pytest.mark.parametrize("a,b,expected", [(5,3,2),(2,2,0),(0,1,-1)])
def test_subtract(a,b,expected):
    assert a-b == expected
```

---

**Q44.** True or False: pytest automatically discovers tests in nested directories.

**Answer:** True – as long as the files follow the naming convention (`test_*.py` or `*_test.py`).

---

**Q45.** How do you assert JSON content in Django REST Framework tests?

**Answer:**

```python
response = client.get(url)
assert response.json() == {"key":"value"}
```

---

## **Section F – Coding Challenges (Hard, 10 Questions)**

**Q46.** Write a pytest test for a function `is_even(n)` that returns True if n is even. Include at least 3 test cases.

**Answer:**

```python
import pytest

def is_even(n):
    return n%2==0

@pytest.mark.parametrize("n,expected", [(2,True),(3,False),(0,True)])
def test_is_even(n,expected):
    assert is_even(n) == expected
```

---

**Q47.** Create a fixture that returns a list of 5 numbers and write a test asserting their sum is correct.

**Answer:**

```python
@pytest.fixture
def numbers():
    return [1,2,3,4,5]

def test_sum(numbers):
    assert sum(numbers) == 15
```

---

**Q48.** Write a pytest-Django test that creates a `User` and asserts the username is stored correctly.

**Answer:**

```python
@pytest.mark.django_db
def test_create_user():
    user = User.objects.create(username="alice")
    assert user.username == "alice"
```

---

**Q49.** Write a test for a Django API POST endpoint `/api/items/` that creates an item with name `"Apple"` and price `1.0`. Assert status code is 201.

**Answer:**

```python
@pytest.mark.django_db
def test_create_item_api(client):
    response = client.post("/api/items/", {"name":"Apple","price":1.0})
    assert response.status_code == 201
```

---

**Q50.** Write a test combining fixture and parametrization: fixture returns a list `[1,2,3]`; test sums the list plus a parameterized value `[0, 10]`.

**Answer:**

```python
@pytest.fixture
def numbers():
    return [1,2,3]

@pytest.mark.parametrize("add_val", [0,10])
def test_sum_with_param(numbers, add_val):
    assert sum(numbers)+add_val in [6,16]
```

---

**Q51–55.** Open-ended or project-based:

* Create a mini Django app with models `Item` and `Order`. Write fixtures, parametrized tests, view tests, and coverage report.

**Evaluation:** Instructors can review test correctness, coverage, and best practices.

---

This **premium quiz**:

* Covers **basic to advanced topics**
* Mixes **multiple-choice, T/F, short answer, and coding challenges**
* Includes **pytest & Django integration**
* Can be **used for evaluation, homework, or certification**

---

