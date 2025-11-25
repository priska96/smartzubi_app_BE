# smartzubi_app_BE

Backend for the SmartZubi application built with FastAPI.

## Prerequisites

- Python 3.10-3.13 (recommended: 3.13)
- pip (Python package installer)

**Note:** Python 3.14+ is not yet supported due to dependencies requiring Rust bindings.

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd smartzubi_app_BE
```

### 2. Create and Activate Virtual Environment

```bash
# Create virtual environment with Python 3.13
python3.13 -m venv venv

# Activate virtual environment
source venv/bin/activate
```

To deactivate the virtual environment later, simply run:
```bash
deactivate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

Create a `.env` file in the root directory with the necessary configuration:

```env
ENVIRONMENT=development
STRIPE_KEY=your_stripe_key
YOUR_DOMAIN=http://localhost:8000
DATABASE_URL=your_database_url
JWT_SECRET=your_jwt_secret
# Add other required environment variables
```

### 5. Run the Backend Server

```bash
# Using uvicorn directly (recommended)
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Or using Python module syntax
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Or using fastapi CLI
fastapi dev app/main.py
```

The `--reload` flag enables auto-reload on code changes (useful for development).

### 6. Access the API

Once the server is running, you can access:

- **API**: http://localhost:8000
- **Interactive API docs (Swagger)**: http://localhost:8000/docs
- **Alternative API docs (ReDoc)**: http://localhost:8000/redoc

## Project Structure

```
app/
├── feature/          # Feature modules (auth, exam, payment, user)
├── routers/          # API route definitions
├── fixtures/         # Test data and fixtures
├── tests/           # Test files
├── main.py          # FastAPI application entry point
├── database.py      # Database configuration
├── models.py        # Database models
└── envConfig.py     # Environment configuration
```

## Running Tests

```bash
pytest
```

## Additional Commands

### Load Fixtures

```bash
python -m app.fixtures.load_fixtures
```

### Format Code

```bash
black app/
```

## Troubleshooting

### Virtual Environment Issues

If you encounter a "bad interpreter" error or your venv isn't working:

```bash
# Deactivate current virtual environment (if active)
deactivate

# Remove the corrupted virtual environment
rm -rf venv

# Create a new virtual environment with Python 3.13
python3.13 -m venv venv

# Activate the new virtual environment
source venv/bin/activate

# Reinstall dependencies
pip install -r requirements.txt
```

### Python Version Too New

If you see errors about Python 3.14+ not being supported:

```bash
# Install Python 3.13 via Homebrew
brew install python@3.13

# Then recreate your venv with Python 3.13 (see above)
```
