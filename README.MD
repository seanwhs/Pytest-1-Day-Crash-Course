# 🚀 Master Pytest in 1 Day: From Zero to Test Hero 🐍

Unlock the power of **automated testing** and supercharge your Python & Django projects — all in a single, hands-on day. Perfect for developers who want **fewer bugs, faster feedback, and cleaner code**.

---

## 🎯 **Who This Course is For**

This crash course is perfect for:

* **Python Developers** who want to write reliable, maintainable code.
* **Django Developers** who need fast, robust automated tests for models and views.
* **Full-Stack Developers** looking to integrate testing into their workflow.
* **QA Engineers / Testers** who want to learn Python testing frameworks.
* **Beginners & Career Switchers** who want hands-on experience in real-world testing.

No prior testing experience required — only basic Python knowledge!

---

## 🔧 **Setup & Tools (30 min)**

Get your environment ready and hit the ground running:

* Install Pytest (the world’s most popular Python testing framework):

```bash
pip install pytest
```

* Using Django? Add Pytest-Django for full integration:

```bash
pip install pytest-django
```

* Organize your project like a pro:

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

---

## 1️⃣ **Basic Tests & Assertions (1 hour)**

Start simple, start strong:

```python
# tests/test_basic.py
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
```

* Run tests with:

```bash
pytest -v
```

* Decode pytest symbols like a ninja:

  * `.` ✅ pass
  * `F` ❌ fail
  * `s` ⚠ skipped

Instant feedback = faster learning + fewer bugs.

---

## 2️⃣ **Fixtures: Setup & Cleanup Made Easy (1 hour)**

Say goodbye to repetitive setup code. Pytest fixtures make testing **clean and reusable**:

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

* Learn **scoped fixtures** for function-level or module-level setup. Save time, reduce clutter.

---

## 3️⃣ **Parametrized Tests: Test More, Faster (30 min)**

One test, multiple scenarios. Less code, more coverage:

```python
import pytest

@pytest.mark.parametrize("x, y, expected", [
    (2, 3, 5),
    (-1, 1, 0),
    (0, 0, 0)
])
def test_add_param(x, y, expected):
    assert x + y == expected
```

---

## 4️⃣ **Exception & Error Testing (15 min)**

Test your code’s **edge cases** like a pro:

```python
import pytest

def divide(a, b):
    return a / b

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

---

## 5️⃣ **Django Integration (1.5 hours)**

Take your Django apps to the next level with Pytest:

* Configure pytest-django:

```ini
[pytest]
DJANGO_SETTINGS_MODULE = myproject.settings
```

* Test models effortlessly:

```python
import pytest
from app.models import Item

@pytest.mark.django_db
def test_create_item():
    item = Item.objects.create(name="Apple", price=0.99)
    assert Item.objects.count() == 1
    assert item.name == "Apple"
```

* Test views:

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

* Run all Django tests in one command:

```bash
pytest
```

---

## 6️⃣ **Advanced Tips (Optional / 45 min)**

* Skip or mark tests that are still in progress:

```python
@pytest.mark.skip(reason="Not implemented yet")
def test_future_feature():
    assert False

@pytest.mark.xfail
def test_known_bug():
    assert 1 / 0
```

* Measure test coverage:

```bash
pip install pytest-cov
pytest --cov=myproject
```

* Organize fixtures globally in `conftest.py` for cleaner, reusable code.

---

## ✅ **By the End of the Day You Will**

* Write Python functions and test them like a pro.
* Use fixtures to **automate setup/cleanup**.
* Parametrize tests for **maximum coverage with minimal code**.
* Test Django models and views seamlessly with pytest-django.
* Run tests with coverage and quickly spot potential issues.

🎯 **Bonus:** Build confidence, reduce bugs, and ship features **faster than ever**.

---

