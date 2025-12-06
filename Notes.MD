# 🐍 Lecture Notes

**Audience:** Python & Django developers, QA engineers, testers, full-stack developers, beginners with Python knowledge
**Goal:** Enable participants to write robust, maintainable tests for Python functions and Django applications.

---

## **1. Introduction to Automated Testing**

**Concept:**
Automated testing is the practice of writing code that verifies the correctness of other code. Unlike manual testing, automated tests can run quickly, consistently, and frequently.

**Why it matters:**

* Reduces human error in testing.
* Detects bugs early in the development process.
* Makes code refactoring safer because tests act as a safety net.
* Supports continuous integration and deployment (CI/CD).

**Discussion Point:**
“Imagine deploying a feature that breaks login functionality. How would automated tests have caught it before it reaches production?”

**Example Analogy:**
Think of automated tests as a **spell-check for your code**—they catch mistakes automatically before you commit or deploy.

---

## **2. Setting Up Your Environment (30 min)**

**Step 1 – Install Pytest:**

```bash
pip install pytest
```

* Pytest is the most popular testing framework in Python.
* Minimal boilerplate; tests are just Python functions prefixed with `test_`.

**Step 2 – Optional: Django Integration:**

```bash
pip install pytest-django
```

* Provides helpers to test models, views, and Django database interactions.

**Step 3 – Project Structure:**

```
myproject/
 ├─ app/
 │   ├─ __init__.py
 │   ├─ models.py
 │   └─ views.py
 └─ tests/
     ├─ test_basic.py
     └─ test_models.py
```

* Organizing tests in a dedicated `tests/` folder keeps your project tidy and scalable.

**Lab Exercise:**

* Scaffold a Python project folder and verify `pytest` installation with:

```bash
pytest --version
```

**Trainer Note:**
Emphasize **minimal setup**—pytest works “out-of-the-box” without complex configuration.

---

## **3. Basic Tests & Assertions (1 hour)**

**Concept:**
Tests are functions that **assert** conditions must hold true. If the assertion fails, pytest marks the test as failed.

**Example:**

```python
# tests/test_basic.py
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
```

**Running Tests:**

```bash
pytest -v
```

**Output Symbols:**

* `.` = pass
* `F` = fail
* `s` = skipped

**Common Mistakes:**

* Forgetting `test_` prefix → pytest will ignore the function.
* Using `print()` instead of assertions → prints do not validate correctness.

**Lab Challenge:**

* Write tests for `subtract`, `multiply`, `divide`.
* Include positive, negative, and zero inputs.

**Discussion:**

* Why assertions are more reliable than manual checks.
* How pytest’s concise syntax reduces boilerplate.

---

## **4. Fixtures – Setup & Cleanup (1 hour)**

**Concept:**
Fixtures provide a reusable way to **set up test data** and clean it up afterward. This avoids duplicating setup code across tests.

**Example:**

```python
import pytest

@pytest.fixture
def sample_list():
    return [1, 2, 3]

def test_list_length(sample_list):
    assert len(sample_list) == 3
```

**Fixture Scopes:**

* `function` → default; runs before each test function.
* `module` → runs once per module.
* `class` → runs once per test class.
* `session` → runs once per test session.

**Lab Challenge:**

* Create a `user_profile` fixture with fields `username`, `email`, `age`.
* Write tests to validate each field.

**Trainer Note:**
Highlight **DRY principle**—fixtures prevent repetitive setup and make tests maintainable.

---

## **5. Parametrized Tests (30 min)**

**Concept:**
Parametrization allows a single test function to **run multiple input-output scenarios**, reducing duplication.

**Example:**

```python
@pytest.mark.parametrize("x, y, expected", [
    (2, 3, 5),
    (-1, 1, 0),
    (0, 0, 0)
])
def test_add_param(x, y, expected):
    assert x + y == expected
```

**Lab Challenge:**

* Parametrize all calculator functions including edge cases like zero, negatives, and very large numbers.

**Discussion:**

* Compare writing multiple individual test functions vs. one parametrized test.
* Demonstrate efficiency and readability gains.

---

## **6. Exception & Error Testing (15 min)**

**Concept:**
Tests can also validate that your code **raises the correct exceptions** for invalid inputs.

**Example:**

```python
def divide(a, b):
    return a / b

def test_divide_by_zero():
    import pytest
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

**Lab Challenge:**

* Test `multiply` function for invalid inputs like strings or None.
* Assert that it raises `TypeError`.

**Discussion:**

* Why testing for exceptions is critical in production code.
* Edge cases often cause bugs; testing them early avoids future failures.

---

## **7. Django Integration – Models (1 hour 15 min)**

**Concept:**
Pytest-Django allows testing **models, database interactions, and constraints** in Django.

**Setup:**

```ini
# pytest.ini
[pytest]
DJANGO_SETTINGS_MODULE = myproject.settings
```

**Example Model:**

```python
from django.db import models

class Item(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=6, decimal_places=2)
```

**Example Test:**

```python
import pytest
from app.models import Item

@pytest.mark.django_db
def test_create_item():
    item = Item.objects.create(name="Apple", price=0.99)
    assert Item.objects.count() == 1
    assert item.name == "Apple"
```

**Lab Challenge:**

* Create `Order` model linked to `Item`.
* Write tests to validate quantity, relationships, and constraints.

**Trainer Note:**

* Emphasize **@pytest.mark.django_db** decorator for database access.
* Explain difference between **unit tests** (logic only) and **integration tests** (database interaction).

---

## **8. Django Integration – Views & APIs (45 min)**

**Concept:**
Test Django views and APIs using the `client` fixture to simulate HTTP requests.

**Example:**

```python
from django.urls import reverse
import pytest

@pytest.mark.django_db
def test_homepage(client):
    url = reverse('home')
    response = client.get(url)
    assert response.status_code == 200
```

**Lab Challenge:**

* Test login view for: successful login, failed login, redirects.
* Optional: test a Django REST Framework API endpoint returning JSON.

**Discussion:**

* Why HTTP status codes should be tested.
* How automated view tests catch regressions in URLs or templates.

---

## **9. Advanced Tips & Coverage (45 min)**

**Skip / XFail Tests:**

```python
@pytest.mark.skip(reason="Not implemented yet")
def test_future_feature(): pass

@pytest.mark.xfail
def test_known_bug(): assert 1 / 0
```

**Coverage Testing:**

```bash
pip install pytest-cov
pytest --cov=myproject
```

**Fixture Organization:**

* Place shared fixtures in `conftest.py` for global availability.

**Lab Challenge:**

* Add skip/xfail markers.
* Measure coverage; aim for >90% coverage on all tests.

**Discussion:**

* Benefits of skipping or marking expected failures.
* How high coverage increases confidence in code quality.

---

## **10. Wrap-Up & Best Practices**

**Key Takeaways:**

* Write tests early and frequently.
* Use fixtures to simplify test setup and cleanup.
* Parametrize tests to cover multiple scenarios efficiently.
* Always handle exceptions and edge cases.
* Use pytest-django for database-backed testing.
* Measure and maintain high coverage.

**Trainer Note:**
Encourage learners to **integrate tests into daily workflow**. Demonstrate that automated tests save time long-term.

---

## **11. Solutions Overview**

**Calculator Functions:**

```python
def add(a,b): return a+b
def subtract(a,b): return a-b
def multiply(a,b): return a*b
def divide(a,b):
    if b==0: raise ZeroDivisionError()
    return a/b
```

**User Profile Fixture:**

```python
@pytest.fixture
def user_profile(): return {"username":"alice","email":"alice@example.com","age":25}
def test_username(user_profile): assert len(user_profile["username"])>0
def test_email(user_profile): assert "@" in user_profile["email"]
def test_age(user_profile): assert 0<user_profile["age"]<120
```

**Parametrized Test Example:**

```python
@pytest.mark.parametrize("a,b,expected", [(2,3,5),(-1,1,0),(0,0,0)])
def test_add_param(a,b,expected): assert add(a,b)==expected
```

**Django Model & View Tests:**

```python
@pytest.mark.django_db
def test_order_creation(Item):
    order = Order.objects.create(item=Item.objects.create(name="Banana", price=0.5), quantity=3)
    assert order.quantity==3
    assert order.item.name=="Banana"

@pytest.mark.django_db
def test_login_view(client):
    url = reverse("login")
    response = client.post(url, {"username":"user","password":"pass"})
    assert response.status_code in [200,302]
```

---

These lecture notes can be used as a **full trainer reference**, **participant handout**, or **self-study guide**, with **verbose explanations, teaching tips, labs, challenges, and solutions**.

---

