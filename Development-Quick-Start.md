# Development Quick Start

## Prerequisites

- Python 3.11 or higher
- MongoDB (local or cloud instance)
- Git

## Clone the Repository

```bash
git clone https://github.com/csed-ucm/psephos.git
```

Or using GitHub CLI:

```bash
gh repo clone csed-ucm/psephos
```

## Set Up Development Environment

### Create Virtual Environment

```bash
pip install virtualenv
python -m venv venv
```

Activate the virtual environment:

**Linux/macOS:**
```bash
source venv/bin/activate
```

**Windows:**
```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

For testing and development tools:
```bash
pip install -r test-requirements.txt
```

## Running the API

### Option 1: Using Main Script

```bash
python main.py run --reload --port 8000
```

### Option 2: Editable Installation

Install the package in editable mode:
```bash
pip install -e .
```

Then run:
```bash
unipoll-api run --reload --port 8000
```

## Configuration

Create a `.env` file in the project root:

```env
MONGODB_URL=mongodb://localhost:27017
SECRET_KEY=your-secret-key-here
ADMIN_EMAIL=admin@example.com
HOST=0.0.0.0
PORT=9000
RELOAD=True
ORIGINS=*
```

Or use the interactive configuration wizard:
```bash
unipoll-api setup
```

## Verify Installation

Once running, visit:
- API Documentation: `http://localhost:9000/docs`
- Alternative Docs: `http://localhost:9000/redoc`
- Health Check: `http://localhost:9000/` (should return API info)

## Next Steps

- Read the [Project Structure](Project-Structure) to understand the codebase
- Learn about [Testing](Testing) to run and write tests
- Check [Libraries and Dependencies](Libraries-and-Dependencies) to understand the tech stack
