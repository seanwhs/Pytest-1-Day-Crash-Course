# 🐍 Pytest 1-Day Crash Course – Learner Guide

**Duration:** 1 Day (8 hours)
**Audience:** Python & Django developers, QA engineers, testers, full-stack developers, beginners with basic Python knowledge
**Goal:** Enable learners to write robust automated tests for Python functions and Django apps

---

## **Table of Contents**

1. Introduction to Testing
2. Setting Up Your Environment
3. Basic Tests & Assertions
4. Fixtures – Setup & Cleanup
5. Parametrized Tests
6. Exception & Error Testing
7. Django Integration – Models
8. Django Integration – Views & APIs
9. Advanced Tips & Coverage
10. Wrap-Up & Best Practices
11. Solutions to Labs

---

## **1. Introduction to Testing**

**Why automated testing?**

* Detect bugs early
* Ensure code reliability
* Reduce manual testing effort
* Make refactoring safer

**Key Concept:** “Test-driven mindset” – write tests alongside or before code to ensure correctness.

---

## **2. Setting Up Your Environment (30 min)**

**Install Pytest:**

```bash
pip install pytest
```

**Install Pytest-Django (Optional):**

```bash
pip install pytest-django
```

**Project Structure Example:**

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

**Verify installation:**

```bash
pytest --version
```

**Lab:** Set up your environment and scaffold the project folder.

---

## **3. Basic Tests & Assertions (1 hour)**

**Objective:** Write your first test functions and understand pytest output.

**Example:**

```python
# tests/test_basic.py
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
```

**Run tests:**

```bash
pytest -v
```

**Symbols:**

* `.` = pass
* `F` = fail
* `s` = skipped

**Lab:** Implement `subtract`, `multiply`, and `divide` functions and write test cases.

---

## **4. Fixtures – Setup & Cleanup (1 hour)**

**Objective:** Create reusable setup objects for tests.

**Example:**

```python
import pytest

@pytest.fixture
def sample_list():
    return [1, 2, 3]

def test_list_length(sample_list):
    assert len(sample_list) == 3
```

**Challenge:**

* Create a user profile fixture with `username`, `email`, and `age`.
* Write tests to validate the fields.

**Tip:** Use fixture scopes (`function`, `module`, `class`, `session`) to optimize setup reuse.

---

## **5. Parametrized Tests (30 min)**

**Objective:** Run the same test with multiple inputs.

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

**Challenge:** Parametrize your calculator functions including edge cases.

---

## **6. Exception & Error Testing (15 min)**

**Objective:** Test code that raises exceptions.

**Example:**

```python
def divide(a, b):
    return a / b

def test_divide_by_zero():
    import pytest
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

**Challenge:** Test `multiply` with invalid inputs and assert exceptions.

---

## **7. Django Integration – Models (1 hour 15 min)**

**Objective:** Test Django models, relationships, and constraints.

**Setup:**

```ini
# pytest.ini
[pytest]
DJANGO_SETTINGS_MODULE = myproject.settings
```

**Example:**

```python
# app/models.py
from django.db import models

class Item(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=6, decimal_places=2)
```

**Test:**

```python
import pytest
from app.models import Item

@pytest.mark.django_db
def test_create_item():
    item = Item.objects.create(name="Apple", price=0.99)
    assert Item.objects.count() == 1
    assert item.name == "Apple"
```

**Challenge:** Create an `Order` model linked to `Item` and test relationships.

---

## **8. Django Integration – Views & APIs (45 min)**

**Objective:** Test Django views, endpoints, and responses.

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

**Challenge:** Test a login view for:

* Correct login
* Incorrect credentials
* Redirect behavior

**Optional:** Test DRF API endpoints.

---

## **9. Advanced Tips & Coverage (45 min)**

* Skip or mark expected failures:

```python
@pytest.mark.skip(reason="Not implemented yet")
def test_future_feature(): pass

@pytest.mark.xfail
def test_known_bug(): assert 1 / 0
```

* Test coverage:

```bash
pip install pytest-cov
pytest --cov=myproject
```

* Organize fixtures in `conftest.py` for reusability.

**Challenge:** Achieve >90% coverage for all tests.

---

## **10. Wrap-Up & Best Practices**

**Key Takeaways:**

* Write tests early and often
* Use fixtures to reduce repetitive setup
* Parametrize tests for efficiency
* Test exceptions and edge cases
* Use pytest-django for models and views
* Maintain high test coverage

**Tip:** Always read pytest output carefully and debug failing tests immediately.

---

## **11. Solutions to Labs**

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
import pytest

@pytest.fixture
def user_profile():
    return {"username":"alice","email":"alice@example.com","age":25}

def test_username(user_profile): assert len(user_profile["username"])>0
def test_email(user_profile): assert "@" in user_profile["email"]
def test_age(user_profile): assert 0<user_profile["age"]<120
```

**Parametrized Tests:**

```python
@pytest.mark.parametrize("a,b,expected", [(2,3,5),(-1,1,0),(0,0,0)])
def test_add_param(a,b,expected): assert add(a,b)==expected
```

**Django Model Test:**

```python
@pytest.mark.django_db
def test_order_creation(Item):
    order = Order.objects.create(item=Item.objects.create(name="Banana", price=0.5), quantity=3)
    assert order.quantity==3
    assert order.item.name=="Banana"
```

**Django View Test:**

```python
@pytest.mark.django_db
def test_login_view(client):
    url = reverse("login")
    response = client.post(url, {"username":"user","password":"pass"})
    assert response.status_code in [200,302]
```

---

