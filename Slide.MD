# 🐍 Pytest 1-Day Crash Course – Slide Deck Outline

---

## **Slide 1 – Title Slide**

**Title:** Pytest 1-Day Crash Course – Hands-On Labs & Solutions
**Subtitle:** Write Python & Django tests like a pro in one day
**Visuals:** Pytest logo, Python logo, Django logo, “Bug-free code, faster feedback” tagline

---

## **Slide 2 – Who This Course is For**

* Python Developers wanting **clean, bug-free code**
* Django Developers testing **models, views, APIs**
* QA Engineers / Testers learning **automated testing**
* Full-stack developers seeking **confidence in code**
* Beginners & career switchers ready for **hands-on labs**

**Tip box:** *No prior testing experience required; only basic Python knowledge.*

---

## **Slide 3 – Learning Outcomes**

By the end of this course, you will:

1. Write Python functions and test them.
2. Use **fixtures** for setup/cleanup.
3. Parametrize tests to cover multiple scenarios.
4. Handle exceptions and edge cases.
5. Write **pytest-django tests** for models, views, and APIs.
6. Run coverage reports and optimize test suites.

**Visual:** Checklist icons with green ticks

---

## **Slide 4 – Setup & Tools**

**Lab 1 – Environment Setup**

* Install pytest: `pip install pytest`
* For Django: `pip install pytest-django`
* Create project structure:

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

**Tip:** Run `pytest --version` to verify installation.

---

## **Slide 5 – Basic Tests & Assertions**

**Lab 2 – First Test Function**

```python
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
```

* Run with `pytest -v`
* Symbols explained:

  * `.` = pass
  * `F` = fail
  * `s` = skipped

**Challenge:** Add subtract, multiply, divide functions and write tests.

---

## **Slide 6 – Fixtures: Reusable Test Data**

**Lab 3 – Setup & Cleanup**

```python
import pytest

@pytest.fixture
def sample_list():
    return [1, 2, 3]

def test_list_length(sample_list):
    assert len(sample_list) == 3
```

**Challenge:** Create **user profile fixture** with username, email, age; write tests validating fields.

**Tip:** Learn fixture scopes: `function`, `module`, `class`, `session`.

---

## **Slide 7 – Parametrized Tests**

**Lab 4 – Multiple Scenarios in One Function**

```python
@pytest.mark.parametrize("x, y, expected", [(2,3,5),(-1,1,0),(0,0,0)])
def test_add_param(x, y, expected):
    assert x + y == expected
```

**Challenge:** Parametrize all calculator functions; include **edge cases**.

---

## **Slide 8 – Exception & Error Testing**

**Lab 5 – Test Edge Cases**

```python
def divide(a, b):
    return a / b

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

**Challenge:** Test multiply function for invalid types; assert correct exception.

---

## **Slide 9 – Django Integration: Model Testing**

**Lab 6 – Models**

* Configure `pytest.ini`:

```ini
[pytest]
DJANGO_SETTINGS_MODULE = myproject.settings
```

* Example model:

```python
class Item(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=6, decimal_places=2)
```

* Pytest-Django test:

```python
@pytest.mark.django_db
def test_create_item():
    item = Item.objects.create(name="Apple", price=0.99)
    assert Item.objects.count() == 1
    assert item.name == "Apple"
```

**Challenge:** Add `Order` model, test relationships, constraints.

---

## **Slide 10 – Django Integration: Views & APIs**

**Lab 7 – Views**

```python
from django.urls import reverse
import pytest

@pytest.mark.django_db
def test_homepage(client):
    url = reverse('home')
    response = client.get(url)
    assert response.status_code == 200
```

**Challenge:**

* Test login view: success, failure, redirect.
* Bonus: test DRF endpoint, JSON, and error codes.

---

## **Slide 11 – Advanced Tips**

* Skip or mark expected failures:

```python
@pytest.mark.skip(reason="Not implemented yet")
def test_future_feature():
    assert False
```

* Coverage check:

```bash
pip install pytest-cov
pytest --cov=myproject
```

**Challenge:** Achieve **>90% coverage** for calculator and Django tests.

**Pro Tip:** Use `conftest.py` for shared fixtures.

---

## **Slide 12 – Solutions (Part 1)**

**Calculator Functions**

```python
def subtract(a,b): return a-b
def multiply(a,b): return a*b
def divide(a,b):
    if b==0: raise ZeroDivisionError()
    return a/b
```

**Tests**:

```python
def test_subtract(): assert subtract(5,3)==2
def test_multiply(): assert multiply(2,3)==6
def test_divide():
    assert divide(6,3)==2
    import pytest
    with pytest.raises(ZeroDivisionError): divide(1,0)
```

---

## **Slide 13 – Solutions (Part 2)**

**User Profile Fixture**

```python
@pytest.fixture
def user_profile(): return {"username":"alice","email":"alice@example.com","age":25}

def test_username(user_profile): assert len(user_profile["username"])>0
def test_email(user_profile): assert "@" in user_profile["email"]
def test_age(user_profile): assert 0<user_profile["age"]<120
```

---

## **Slide 14 – Solutions (Part 3)**

**Parametrized Tests**

```python
@pytest.mark.parametrize("a,b,expected",[(2,3,5),(-1,1,0),(0,0,0)])
def test_add_param(a,b,expected): assert add(a,b)==expected
```

**Django Model & View Tests**:

```python
@pytest.mark.django_db
def test_order_creation(Item):
    order=Order.objects.create(item=Item.objects.create(name="Banana",price=0.5),quantity=3)
    assert order.quantity==3
    assert order.item.name=="Banana"

@pytest.mark.django_db
def test_login_view(client):
    url=reverse("login")
    response=client.post(url, {"username":"user","password":"pass"})
    assert response.status_code in [200,302]
```

---

## **Slide 15 – Summary & Key Takeaways**

* Pytest is **simple, powerful, and flexible**.
* Fixtures = reusable setup & cleanup.
* Parametrization = test multiple cases efficiently.
* Handle exceptions to cover edge cases.
* Pytest-Django = test models, views, and APIs.
* Coverage + best practices = maintainable, reliable tests.

**Tip:** Practice daily; add tests to real projects to master skills.

---

