# 🐍 Pytest 1-Day Crash Course – Lesson Plan

**Duration:** 8 hours (1 full day)
**Audience:** Python & Django developers, QA engineers, testers, full-stack developers, beginners with basic Python knowledge
**Goal:** Enable participants to write robust automated tests for Python functions and Django apps, with hands-on labs and solutions.

---

## **Session 1: Introduction & Setup**

**Time:** 30 min
**Objectives:**

* Understand the benefits of automated testing.
* Set up pytest and pytest-django environments.

**Activities:**

1. Presentation: “Why Test Your Code?”
2. Demo: Installing pytest and pytest-django
3. Lab: Scaffold project folder and verify environment

**Deliverables:**

* Working pytest environment
* Initial project folder structure

---

## **Session 2: Basic Tests & Assertions**

**Time:** 1 hour
**Objectives:**

* Write simple test functions.
* Use assertions to validate results.
* Understand pytest output symbols.

**Activities:**

1. Mini-lecture: Writing your first test function
2. Lab: Implement `add(a,b)` and test cases
3. Challenge: Implement `subtract`, `multiply`, `divide` with tests

**Discussion:**

* How to read pytest output
* Common mistakes and assertion errors

**Deliverables:**

* Basic test suite for calculator functions

---

## **Session 3: Fixtures – Setup & Cleanup**

**Time:** 1 hour
**Objectives:**

* Introduce pytest fixtures
* Automate setup and cleanup of test data
* Explore fixture scopes

**Activities:**

1. Lecture: `@pytest.fixture` usage and scope options
2. Lab: Create a sample list fixture and test functions
3. Challenge: Create a user profile fixture and write validation tests

**Deliverables:**

* Reusable fixtures for multiple tests
* Clean, DRY test code

---

## **Session 4: Parametrized Tests**

**Time:** 30 min
**Objectives:**

* Test multiple inputs with one test function
* Reduce duplication in test code

**Activities:**

1. Lecture: `@pytest.mark.parametrize` syntax
2. Lab: Parametrize calculator functions
3. Challenge: Include edge cases like zero, negative numbers, and large numbers

**Deliverables:**

* Parametrized test functions covering multiple scenarios

---

## **Session 5: Exception & Error Testing**

**Time:** 15 min
**Objectives:**

* Test for exceptions and edge cases
* Assert exception types and messages

**Activities:**

1. Mini-lecture: `pytest.raises`
2. Lab: Test divide by zero and invalid input types
3. Challenge: Extend multiply function to handle invalid input types

**Deliverables:**

* Tests covering edge cases and exception handling

---

## **Session 6: Django Integration – Models**

**Time:** 1 hour 15 min
**Objectives:**

* Write pytest-django tests for models
* Test object creation, relationships, and constraints

**Activities:**

1. Lecture: Pytest-Django setup (`pytest.ini`, `DJANGO_SETTINGS_MODULE`)
2. Lab: Create `Item` model and test creation
3. Challenge: Create `Order` model linked to `Item` and test relationships

**Deliverables:**

* Fully tested Django models
* Understanding of database-backed testing

---

## **Session 7: Django Integration – Views & APIs**

**Time:** 45 min
**Objectives:**

* Test Django views and REST APIs
* Assert status codes, redirects, and JSON responses

**Activities:**

1. Lecture: Using Django `client` in tests
2. Lab: Test homepage view
3. Challenge: Test login view (success/failure/redirect) and DRF API endpoint

**Deliverables:**

* Tested views and endpoints
* Confident use of `client` in pytest

---

## **Session 8: Advanced Tips & Coverage**

**Time:** 45 min
**Objectives:**

* Skip or mark expected failures (`@pytest.mark.skip`, `@pytest.mark.xfail`)
* Measure test coverage and improve it
* Organize fixtures in `conftest.py`

**Activities:**

1. Lecture: Advanced markers and coverage tools
2. Lab: Add skip/xfail markers, run coverage report
3. Challenge: Achieve >90% coverage on calculator and Django tests

**Deliverables:**

* Clean, maintainable, high-coverage test suite

---

## **Session 9: Wrap-Up & Review**

**Time:** 30 min
**Objectives:**

* Review key concepts
* Discuss best practices
* Showcase solutions

**Activities:**

1. Review: Fixtures, parametrization, exception handling, Django integration
2. Discuss: Common pitfalls and best practices
3. Solutions review: Calculator functions, fixtures, parametrized tests, Django models & views

**Deliverables:**

* Participants leave with **working tests and solutions**
* Portfolio-ready test suite

---

## **Optional Bonus Exercises**

* Write tests for **edge cases in production code**
* Refactor tests for **reusability and clarity**
* Add tests for a **Django REST API with multiple endpoints**

---

## **Materials Provided**

* Slide deck with code examples
* Lab exercises with instructions
* Solutions to all labs
* Suggested reading & resources

---

