# Local Testing

## Back End Testing

## [Pytest](https://docs.pytest.org/)

This library is used for unit testing. An alternative to default unit-testing package. The biggest difference between two libraries is that Pytest can run tests simultaneously for saving time. It supports [Fixtures](https://docs.pytest.org/en/6.2.x/fixture.html) and use testing asynchronous functions. Most importantly it comes almost ready out of the box with [FastAPI](https://fastapi.tiangolo.com/).

Pytest can be run on specific files or the whole directory:
```console
$ pytest
$ pytest .
$ pytest tests/test_1_users.py
```

In addition, test occasionally print out the information(custom messages) about the current test. By default pytest hides user output, this can be fixed with `-s` argument. 
For example:

```console
$ pytest -s
=============================== test session starts ================================
platform linux -- Python 3.11.0, pytest-7.2.0, pluggy-1.0.0
rootdir: /home/mpisman/Documents/PollingApp, configfile: pytest.ini, testpaths: tests
plugins: trio-0.8.0, anyio-3.6.2, cov-4.0.0, Faker-15.3.2, asyncio-0.20.2
asyncio: mode=Mode.AUTO
collected 10 items

tests/test_1_users.py

TESTING:  Registering new user:  agilbert@ucmerced.edu
INFO:     User 639e94f54c8775804e127b92 has registered.
SUCCESS:  New user ha been registered:  agilbert@ucmerced.edu with id:  639e94f54c8775804e127b92
.

TESTING:  Attempting to register a new user with an existing email:  agilbert@ucmerced.edu
SUCCESS:  The new user failed to register because email already exists:  agilbert@ucmerced.edu
.

TESTING:  Attempting to login with incorrect email
SUCCESS:  The new user received a 404 "LOGIN_BAD_CREDENTIALS" error
.

TESTING:  Attempting to login with incorrect password
SUCCESS:  The new user received a 404 "LOGIN_BAD_CREDENTIALS" error
.
```

### Naming convention

For pytest to recognize test files, the file name should have a prefix `test_`. By default, pytest runs test files in the alphabetical order, so to make test run in a specific order, the easiest solution is to name them as `test_ORDER_NAME`, where order is an integer, and name is a short description of the test.
For instance:
`./tests/test_1_users.py`
`./tests/test_2_groups.py`

### Pytest configuration

The small configuration can found in `./pytest.ini`:
 - Sets pytest to use asyncio
 - Adds all files inside `./tests/` for testing
 - Specifies some common warning which should not be displayed

### Fixtures

Another file, `./tests/conftest.py`, provides fixtures for database use and asynhronous client to make requests in the same session. 

Pytest Coverage
We use [pytest-cov](https://pytest-cov.readthedocs.io/) to provide additional information of testing coverage in terms of code lines. Basically, the pytest keeps track of which lines of source code have been executed during tests. Ideally, the coverage should be near 100% on all files, which would indicate that all code has been tested in some way.

Here is example of coverage report that will be provided at the end of each test:
```
---------- coverage: platform linux, python 3.11.0-final-0 -----------
Name                         Stmts   Miss  Cover
------------------------------------------------
app/__init__.py                  0      0   100%
app/app.py                      24      0   100%
app/config.py                   12      0   100%
app/exceptions/__init__.py       1      0   100%
app/exceptions/group.py         30     11    63%
app/exceptions/user.py          19      9    53%
------------------------------------------------
TOTAL                          474    105    78%
```
In the example above, since some of the exceptions were not tested, we only got partial coverage.

## [Faker](https://faker.readthedocs.io/)

This Library is used for generating random data such as names, email, address, etc. It's useful for testing.

```python
fake = faker.Fake()
print(fake.email)
```

## Tests:

### Test User functionality:

### Test Group functionality:

### Flake8

### Tox

# Postman Testing

## About

## Tests

## Flows

# GitHub Actions

## Automated testing

