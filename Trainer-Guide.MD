# 🐍 Pytest 1-Day Crash Course – Trainer’s Guide

**Duration:** 8 hours (1 full day)
**Audience:** Python & Django developers, QA engineers, testers, full-stack developers, beginners with basic Python knowledge
**Goal:** Enable participants to write robust automated tests for Python functions and Django apps, with hands-on labs and solutions

---

## **Trainer Preparation**

* **Prerequisites:**

  * Python 3.x installed
  * (Optional) Django installed for Django labs
  * IDE or text editor (VSCode recommended)
* **Required Packages:**

  * `pytest`
  * `pytest-django` (for Django labs)
  * `pytest-cov` (optional, for coverage)
* **Materials:**

  * Slide deck
  * Lab instructions for participants
  * Pre-prepared solution files
  * Example Django project (optional)

---

## **Agenda & Detailed Plan**

| Time        | Topic                                 | Objectives                                              | Activity / Lab                                                                      | Trainer Notes                                                                             |
| ----------- | ------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 09:00–09:30 | **Introduction & Setup**              | Understand benefits of testing, setup environment       | Slide presentation, demo installation, scaffold project folder                      | Emphasize importance of automated testing; verify participants can run `pytest --version` |
| 09:30–10:30 | **Basic Tests & Assertions**          | Write test functions, use assertions, understand output | Lab: Implement `add(a,b)`, write tests; Challenge: `subtract`, `multiply`, `divide` | Demonstrate `pytest -v` output; discuss `.` = pass, `F` = fail, `s` = skipped             |
| 10:30–11:30 | **Fixtures – Setup & Cleanup**        | Introduce reusable test data, fixture scopes            | Lab: Sample list fixture; Challenge: user profile fixture                           | Explain fixture scopes: `function`, `module`, `class`, `session`; highlight DRY principle |
| 11:30–12:00 | **Parametrized Tests**                | Test multiple inputs with one function                  | Lab: Parametrize calculator functions; Challenge: include edge cases                | Show how parametrization reduces duplicate code; encourage using multiple test cases      |
| 12:00–12:15 | **Exception & Error Testing**         | Test exceptions and edge cases                          | Lab: Divide by zero; Challenge: multiply with invalid types                         | Discuss importance of catching expected exceptions for robust code                        |
| 12:15–01:15 | **Lunch Break**                       | —                                                       | —                                                                                   | —                                                                                         |
| 01:15–02:30 | **Django Integration – Models**       | Test models, relationships, constraints                 | Lab: `Item` model test; Challenge: `Order` model test                               | Explain `pytest.mark.django_db`; guide participants on setting `pytest.ini`               |
| 02:30–03:15 | **Django Integration – Views & APIs** | Test views, endpoints, responses                        | Lab: homepage view test; Challenge: login view, DRF API test                        | Demonstrate using `client`; discuss testing redirects, status codes, and JSON             |
| 03:15–04:00 | **Advanced Tips & Coverage**          | Skip/xfail, coverage, organizing fixtures               | Lab: Add skip/xfail markers, run coverage; Challenge: achieve >90% coverage         | Explain `conftest.py` for shared fixtures; demonstrate `pytest-cov`                       |
| 04:00–04:30 | **Wrap-Up & Review**                  | Review key concepts, showcase solutions                 | Discuss labs, review solutions, Q&A                                                 | Encourage participants to continue testing projects; highlight best practices             |
| 04:30–05:00 | **Optional Bonus Labs**               | Reinforce learning                                      | Lab: edge cases, refactor tests, DRF API                                            | Allow advanced participants to explore more complex scenarios                             |

---

## **Teaching Tips**

1. **Engagement:**

   * Ask participants to read pytest output aloud and interpret results.
   * Encourage pair programming during labs.
   * Use mini-quizzes after each session (e.g., “What symbol represents a skipped test?”).

2. **Hands-On Emphasis:**

   * Each concept should have a **demo → lab → challenge → review** flow.
   * Show **common mistakes** intentionally and explain the fix.

3. **Pacing:**

   * Keep each lab small but meaningful.
   * Adjust timing if participants need extra help, especially with Django labs.

4. **Discussion Points:**

   * Why fixtures improve test maintainability.
   * How parametrization reduces duplicate tests.
   * Benefits of testing exceptions and edge cases.
   * Importance of test coverage and best practices in production code.

---

## **Lab Exercises & Solutions**

**Lab 2 – Calculator Functions**

```python
def add(a,b): return a+b
def subtract(a,b): return a-b
def multiply(a,b): return a*b
def divide(a,b):
    if b==0: raise ZeroDivisionError()
    return a/b

def test_add(): assert add(2,3)==5
def test_subtract(): assert subtract(5,3)==2
def test_multiply(): assert multiply(2,3)==6
def test_divide():
    import pytest
    assert divide(6,3)==2
    with pytest.raises(ZeroDivisionError): divide(1,0)
```

**Lab 3 – User Profile Fixture**

```python
import pytest

@pytest.fixture
def user_profile():
    return {"username":"alice","email":"alice@example.com","age":25}

def test_username(user_profile): assert len(user_profile["username"])>0
def test_email(user_profile): assert "@" in user_profile["email"]
def test_age(user_profile): assert 0<user_profile["age"]<120
```

**Lab 4 – Parametrized Tests**

```python
@pytest.mark.parametrize("a,b,expected", [(2,3,5),(-1,1,0),(0,0,0)])
def test_add_param(a,b,expected): assert add(a,b)==expected
```

**Lab 6 – Django Model Tests**

```python
@pytest.mark.django_db
def test_order_creation(Item):
    order = Order.objects.create(item=Item.objects.create(name="Banana",price=0.5),quantity=3)
    assert order.quantity==3
    assert order.item.name=="Banana"
```

**Lab 7 – Django View Tests**

```python
@pytest.mark.django_db
def test_login_view(client):
    url = reverse("login")
    response = client.post(url, {"username":"user","password":"pass"})
    assert response.status_code in [200,302]
```

---

## **Optional Bonus Labs**

* Edge case testing for production functions.
* Refactoring test code for reusability.
* Testing Django REST API endpoints with multiple responses.

---

## **Trainer Notes**

* Encourage participants to **run pytest frequently**.
* Emphasize **reading output carefully** for debugging.
* Provide hints instead of full solutions to encourage problem-solving.
* Monitor pacing and give **extra support during Django labs**.

---

