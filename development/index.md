# Development

## Quick Start

### Clone the repository:

```bash
git clone https://github.com/unipoll/api.git
```

Or using GitHub CLI:

```bash
gh repo clone unipoll/api
```

### Create a virtual environment:

```bash
$ pip install virtualenv
```

```bash
$ python -m venv venv
```

Activate the virtual environment with

```bash
$ source venv/bin/activate
```

### Install dependencies:

```bash
$ pip install -r test-requirements.txt
```

### Run the app:

You can use the `main.py` script to run the app.

```bash
$ python -b main.py run --reload --port 8000
```

### Install editable package:

Alternatively, you can install the package in [editable mode](https://pip.pypa.io/en/stable/cli/pip_install/#editable-installs). Editable mode allows you to make changes to the source code and see the changes reflected immediately.

```bash
$ pip install -e .
```

```bash
$ unipoll-api run --reload --port 8000
```

