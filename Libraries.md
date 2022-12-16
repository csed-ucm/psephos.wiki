# About

This file lists the libraries used in this project with a link for the documentation, a short description, an explanation of use, and optional examples.

## Python Libraries

### [FastAPI](https://fastapi.tiangolo.com/)

FastAPI is a framework to create back-end server APIs, an alternative to [Flask](https://flask.palletsprojects.com/en/2.2.x/) or [Django](https://www.djangoproject.com/). Compared to other frameworks, it's minimal, yet provides most common functionalities for creating web API. FastAPI supports HTTP requests as well as web-sockets protocols, both of which are used in PollingApp project.  
Important aspect of FastAPI is multi threading support of asynchronous tasks, which allows handling many requests simultaneously as well as scheduling heavy tasks to not conjugate the app flow. For those reason, this framework is a popular choice due to great performance(on part due to uvicorn event loop) as well as extensive [documention](https://fastapi.tiangolo.com/)

### [FastApi Users](https://python-devtools.helpmanual.io/)

Framework that is build on top of fast-api to provide User functionality

### [Pytest](https://fastapi.tiangolo.com/)

This library is used for unit testing. An alternative to default unit-testing package. The biggest difference between two libraries is that Pytest can run tests simultaneously for saving time. It supports [Fixtures](https://docs.pytest.org/en/6.2.x/fixture.html) and use testing asynchronous functions. Most importantly it comes almost ready out of the box with [FastAPI](https://fastapi.tiangolo.com/).

### [Faker](https://faker.readthedocs.io/)

This Library is used for generating random data such as names, email, address, etc. It's useful for testing.
```python
fake = faker.Fake()
print(fake.email)

### [Beanie](https://beanie-odm.dev/)

### [Distutils](https://docs.python.org/3/distutils/)

### [Pydantic](https://docs.pydantic.dev)
```