# 🚀 Pytest 1-Day Crash Course: Hands-On Labs 🐍

Master **automated testing** in Python & Django in just **one intensive day**.
Learn by doing: code, test, and validate your work, then check solutions at the end.

---

## 🎯 **Who This Course is For**

* **Python Developers** who want clean, bug-free code.
* **Django Developers** testing models, views, and APIs.
* **QA Engineers / Testers** learning automated Python testing.
* **Full-Stack Developers** looking for confidence in their code.
* **Beginners & Career Switchers** ready for hands-on experience.

Prerequisite: basic Python knowledge.

---

## 🔧 **Setup & Tools (30 min)**

**Lab 1: Get Ready to Test**

1. Install Pytest:

```bash
pip install pytest
```

2. If using Django, install Pytest-Django:

```bash
pip install pytest-django
```

3. Scaffold a project:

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

4. Verify installation:

```bash
pytest --version
```

---

## 1️⃣ **Basic Tests & Assertions (1 hour)**

**Lab 2: Test Your First Function**

1. Implement a simple function in `tests/test_basic.py`:

```python
def add(a, b):
    return a + b
```

2. Write a test:

```python
def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
```

3. Run tests:

```bash
pytest -v
```

**Challenge:**

* Add `subtract`, `multiply`, `divide` functions and write tests for positive, negative, and zero inputs.

---

## 2️⃣ **Fixtures: Reusable Test Data (1 hour)**

**Lab 3: Automate Setup**

```python
import pytest

@pytest.fixture
def sample_list():
    return [1, 2, 3]

def test_list_length(sample_list):
    assert len(sample_list) == 3

def test_list_sum(sample_list):
    assert sum(sample_list) == 6
```

**Challenge:**

* Create a fixture for a **user profile dictionary** with `username`, `email`, `age`.
* Write tests to check username uniqueness, email format, and age limits.

---

## 3️⃣ **Parametrized Tests (30 min)**

**Lab 4: Test Multiple Inputs**

```python
@pytest.mark.parametrize("x, y, expected", [
    (2, 3, 5),
    (-1, 1, 0),
    (0, 0, 0)
])
def test_add_param(x, y, expected):
    assert x + y == expected
```

**Challenge:**

* Parametrize all calculator functions with at least 3 test cases each.
* Include edge cases like negative numbers, zero, and large numbers.

---

## 4️⃣ **Exception & Error Testing (15 min)**

**Lab 5: Test Edge Cases**

```python
def divide(a, b):
    return a / b

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

**Challenge:**

* Test your `multiply` function for invalid input types.
* Assert that the correct exceptions are raised.

---

## 5️⃣ **Django Integration Labs (1.5 hours)**

**Lab 6: Test Models**

1. Configure `pytest.ini`:

```ini
[pytest]
DJANGO_SETTINGS_MODULE = myproject.settings
```

2. Example model:

```python
# app/models.py
from django.db import models

class Item(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=6, decimal_places=2)
```

3. Pytest-Django test:

```python
import pytest
from app.models import Item

@pytest.mark.django_db
def test_create_item():
    item = Item.objects.create(name="Apple", price=0.99)
    assert Item.objects.count() == 1
    assert item.name == "Apple"
```

**Challenge:**

* Create an `Order` model linked to `Item`.
* Test creation, relationships, and constraints.

---

**Lab 7: Test Views**

```python
from django.urls import reverse
import pytest

@pytest.mark.django_db
def test_homepage(client):
    url = reverse('home')
    response = client.get(url)
    assert response.status_code == 200
    assert b"Welcome" in response.content
```

**Challenge:**

* Test a login view: correct login, incorrect credentials, and redirect behavior.
* Bonus: test a DRF API endpoint for JSON response and error codes.

---

## 6️⃣ **Advanced Labs & Best Practices (45 min)**

* Skip or mark expected failures:

```python
@pytest.mark.skip(reason="Not implemented yet")
def test_future_feature():
    assert False

@pytest.mark.xfail
def test_known_bug():
    assert 1 / 0
```

* Test coverage:

```bash
pip install pytest-cov
pytest --cov=myproject
```

**Challenge:**

* Achieve **>90% code coverage** for your calculator and Django tests.
* Refactor fixtures for **reusability**.

---

## ✅ **End-of-Day Achievements**

* Write Python functions and test them.
* Use fixtures for automated setup/cleanup.
* Parametrize tests and handle exceptions confidently.
* Test Django models, views, and APIs.
* Run coverage reports and optimize test suites.
* Apply **real-world testing best practices**.

🎯 **Bonus:** Leave with a **portfolio of tested code** ready for production or GitHub.

---

## 📝 **Solutions**

### Lab 2 – Calculator Functions

```python
def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ZeroDivisionError("Cannot divide by zero")
    return a / b

def test_subtract():
    assert subtract(5, 3) == 2
    assert subtract(0, 1) == -1

def test_multiply():
    assert multiply(2, 3) == 6
    assert multiply(0, 10) == 0

def test_divide():
    assert divide(6, 3) == 2
    import pytest
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

### Lab 3 – User Profile Fixture

```python
@pytest.fixture
def user_profile():
    return {"username": "alice", "email": "alice@example.com", "age": 25}

def test_username(user_profile):
    assert len(user_profile["username"]) > 0

def test_email(user_profile):
    assert "@" in user_profile["email"]

def test_age(user_profile):
    assert 0 < user_profile["age"] < 120
```

### Lab 4 – Parametrized Calculator Tests

```python
@pytest.mark.parametrize("a, b, expected", [(2, 3, 5), (-1, 1, 0), (0, 0, 0)])
def test_add_param(a, b, expected):
    assert add(a, b) == expected
```

### Lab 5 – Exception Test

```python
def test_multiply_type_error():
    import pytest
    with pytest.raises(TypeError):
        multiply("a", 2)
```

### Lab 6 – Django Model Test

```python
@pytest.mark.django_db
def test_order_creation(Item):
    order = Order.objects.create(item=Item.objects.create(name="Banana", price=0.5), quantity=3)
    assert order.quantity == 3
    assert order.item.name == "Banana"
```

### Lab 7 – Django View Test

```python
@pytest.mark.django_db
def test_login_view(client):
    url = reverse("login")
    response = client.post(url, {"username": "user", "password": "pass"})
    assert response.status_code in [200, 302]
```

---

