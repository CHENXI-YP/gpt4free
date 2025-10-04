# Installation Guide

Complete guide for installing and setting up the gpt4free project.

## Table of Contents

- [Requirements](#requirements)
- [Installation Methods](#installation-methods)
  - [Standard Installation](#standard-installation)
  - [Poetry Installation](#poetry-installation)
  - [Docker Installation](#docker-installation)
- [Platform-Specific Instructions](#platform-specific-instructions)
- [Dependency Details](#dependency-details)
- [Configuration](#configuration)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

---

## Requirements

### System Requirements

- **Python**: 3.7 or higher (3.9+ recommended)
- **Operating System**: Linux, macOS, or Windows
- **Memory**: Minimum 2GB RAM
- **Disk Space**: Approximately 500MB for dependencies

### Required Software

- Python 3.7+
- pip (Python package manager)
- git (for cloning the repository)
- Optional: Docker (for containerized deployment)
- Optional: Poetry (for dependency management)

---

## Installation Methods

### Standard Installation

#### Step 1: Clone the Repository

```bash
# Clone the repository
git clone https://github.com/xtekky/gpt4free.git

# Navigate to the project directory
cd gpt4free
```

#### Step 2: Create Virtual Environment (Recommended)

**Linux/macOS:**

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate
```

**Windows:**

```cmd
# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate
```

#### Step 3: Install Dependencies

```bash
# Install required packages
pip3 install -r requirements.txt

# Verify installation
python3 -c "import gpt4free; print('Installation successful!')"
```

---

### Poetry Installation

Poetry provides better dependency management and reproducible builds.

#### Step 1: Install Poetry

**Linux/macOS:**

```bash
curl -sSL https://install.python-poetry.org | python3 -
```

**Windows (PowerShell):**

```powershell
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | python -
```

#### Step 2: Install Project with Poetry

```bash
# Clone repository
git clone https://github.com/xtekky/gpt4free.git
cd gpt4free

# Install dependencies with Poetry
poetry install

# Activate Poetry shell
poetry shell

# Verify installation
python -c "import gpt4free; print('Installation successful!')"
```

---

### Docker Installation

Docker provides an isolated, containerized environment.

#### Method 1: Build from Dockerfile

```bash
# Clone repository
git clone https://github.com/xtekky/gpt4free.git
cd gpt4free

# Build Docker image
docker build -t gpt4free:latest .

# Run container
docker run -p 8501:8501 gpt4free:latest

# Access GUI at http://localhost:8501
```

#### Method 2: Docker Compose

```bash
# Clone repository
git clone https://github.com/xtekky/gpt4free.git
cd gpt4free

# Start services
docker-compose up --build -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

#### Docker Compose Configuration

The `docker-compose.yaml` file includes:

```yaml
version: '3'
services:
  gpt4free:
    build: .
    ports:
      - "8501:8501"
    environment:
      - PYTHONUNBUFFERED=1
    volumes:
      - ./gpt4free:/app/gpt4free
```

---

## Platform-Specific Instructions

### Linux (Ubuntu/Debian)

```bash
# Update package list
sudo apt update

# Install Python and pip
sudo apt install python3 python3-pip python3-venv git -y

# Install Firefox (for Selenium with Poe)
sudo apt install firefox firefox-geckodriver -y

# Clone and install
git clone https://github.com/xtekky/gpt4free.git
cd gpt4free
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt
```

### macOS

```bash
# Install Homebrew (if not installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python
brew install python@3.11

# Install Git
brew install git

# Install Firefox (for Selenium with Poe)
brew install --cask firefox

# Clone and install
git clone https://github.com/xtekky/gpt4free.git
cd gpt4free
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt
```

### Windows

#### Using Command Prompt

```cmd
# Install Python from python.org (if not installed)
# Download from: https://www.python.org/downloads/

# Install Git from git-scm.com (if not installed)
# Download from: https://git-scm.com/download/win

# Clone repository
git clone https://github.com/xtekky/gpt4free.git
cd gpt4free

# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

#### Using WSL (Windows Subsystem for Linux)

```bash
# Enable WSL and install Ubuntu
wsl --install

# Follow Linux instructions inside WSL
```

---

## Dependency Details

### Core Dependencies

The `requirements.txt` includes:

```txt
websocket-client      # WebSocket support
requests              # HTTP library
tls-client            # TLS/SSL client
pypasser              # reCAPTCHA solver
names                 # Name generation
colorama              # Terminal colors
curl_cffi             # cURL FFI bindings
streamlit==1.21.0     # Web GUI framework
selenium              # Browser automation
fake-useragent        # User agent spoofing
twocaptcha            # CAPTCHA solver
pydantic              # Data validation
pymailtm              # Temporary email
Levenshtein           # String similarity
```

### Optional Dependencies

For specific providers:

```bash
# For ForeFront provider
pip install xtempmail faker

# For advanced features
pip install aiohttp asyncio

# For development
pip install pytest black flake8
```

---

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```bash
# Default provider
GPT4FREE_DEFAULT_PROVIDER=You

# Proxy settings
GPT4FREE_PROXY=

# Logging
GPT4FREE_LOG_LEVEL=INFO

# Streamlit configuration
STREAMLIT_SERVER_PORT=8501
STREAMLIT_SERVER_ADDRESS=localhost
```

### Provider-Specific Configuration

#### ForeFront

```python
# accounts.txt - Store ForeFront tokens
email@example.com:token123
email2@example.com:token456
```

#### Poe/Quora

```python
# quora/cookies.txt - Store Poe cookies
cookie1_value
cookie2_value
```

#### CoCalc

```python
# Store session cookie
COCALC_COOKIE=your_session_cookie
```

---

## Verification

### Test Installation

```python
# test_installation.py
from gpt4free import Completion, Provider

# Test Theb provider (no auth required)
try:
    response = Completion.create(
        provider=Provider.Theb,
        prompt="Say 'Installation successful!'"
    )
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

Run the test:

```bash
python test_installation.py
```

### Test Individual Providers

#### Test Theb

```python
from gpt4free import theb

for chunk in theb.Completion.create(prompt="Hello"):
    print(chunk, end='', flush=True)
```

#### Test You

```python
from gpt4free import you

response = you.Completion.create(prompt="What is AI?")
print(response.text)
```

#### Test GUI

```bash
# Copy GUI to root
cp gui/streamlit_app.py .

# Run Streamlit
streamlit run streamlit_app.py

# Should open browser at http://localhost:8501
```

---

## Troubleshooting

### Common Issues

#### ImportError: No module named 'gpt4free'

**Solution:**

```bash
# Add project to Python path
export PYTHONPATH="${PYTHONPATH}:/path/to/gpt4free"

# Or install in editable mode
pip install -e .
```

#### SSL Certificate Errors

**Solution:**

```bash
# Upgrade certifi
pip install --upgrade certifi

# Or disable SSL verification (not recommended)
export PYTHONHTTPSVERIFY=0
```

#### geckodriver Not Found (Poe Provider)

**Linux:**

```bash
# Download geckodriver
wget https://github.com/mozilla/geckodriver/releases/download/v0.33.0/geckodriver-v0.33.0-linux64.tar.gz

# Extract
tar -xvzf geckodriver-v0.33.0-linux64.tar.gz

# Move to PATH
sudo mv geckodriver /usr/local/bin/
sudo chmod +x /usr/local/bin/geckodriver
```

**macOS:**

```bash
brew install geckodriver
```

**Windows:**

```powershell
# Download from https://github.com/mozilla/geckodriver/releases
# Extract and add directory to PATH
```

#### Connection Timeout Errors

**Solution:**

```python
# Use proxy
from gpt4free import Completion, Provider

response = Completion.create(
    provider=Provider.Theb,
    prompt="Hello",
    proxy="your_proxy:port"
)
```

#### Rate Limiting

**Solution:**

```python
import time
from gpt4free import Completion, Provider

def retry_with_backoff(provider, prompt, max_retries=3):
    for i in range(max_retries):
        try:
            return Completion.create(provider=provider, prompt=prompt)
        except Exception as e:
            if i == max_retries - 1:
                raise
            wait_time = 2 ** i
            print(f"Retry in {wait_time}s...")
            time.sleep(wait_time)
```

#### Memory Issues

**Solution:**

```python
# Use streaming for large responses
from gpt4free import theb

for chunk in theb.Completion.create(prompt="Long response"):
    print(chunk, end='', flush=True)
    # Process chunk immediately instead of storing
```

---

## Post-Installation Steps

### 1. Update Dependencies

```bash
# Update pip
pip install --upgrade pip

# Update all packages
pip install --upgrade -r requirements.txt
```

### 2. Set Up Accounts (Optional)

For providers requiring authentication:

```bash
# Create ForeFront account
python -c "from gpt4free import forefront; print(forefront.Account.create())"

# Create Poe account
python -c "from gpt4free import quora; print(quora.Account.create())"
```

### 3. Configure Proxies (Optional)

```bash
# Test proxy
curl --proxy http://your_proxy:port https://api.ipify.org
```

### 4. Run Tests

```bash
# Run all tests
python -m pytest testing/

# Run specific provider test
python testing/theb_test.py
```

---

## Development Setup

### For Contributors

```bash
# Clone repository
git clone https://github.com/xtekky/gpt4free.git
cd gpt4free

# Create development environment
python3 -m venv venv
source venv/bin/activate

# Install with dev dependencies
pip install -e ".[dev]"

# Install pre-commit hooks
pip install pre-commit
pre-commit install

# Run tests
pytest

# Format code
black gpt4free/
```

### IDE Setup

#### VS Code

Create `.vscode/settings.json`:

```json
{
  "python.linting.enabled": true,
  "python.linting.pylintEnabled": true,
  "python.formatting.provider": "black",
  "python.testing.pytestEnabled": true,
  "python.testing.unittestEnabled": false
}
```

#### PyCharm

1. File > Settings > Project > Python Interpreter
2. Add virtual environment
3. Install requirements.txt
4. Configure pytest as default test runner

---

## Uninstallation

### Remove Installation

```bash
# Deactivate virtual environment
deactivate

# Remove project directory
cd ..
rm -rf gpt4free/

# Or if installed with pip
pip uninstall gpt4free
```

### Clean Up Docker

```bash
# Remove containers
docker-compose down

# Remove images
docker rmi gpt4free:latest

# Remove volumes
docker volume prune
```

---

## Next Steps

After successful installation:

1. Read the [API Documentation](API.md)
2. Explore [Provider-Specific Documentation](PROVIDERS.md)
3. Try [Examples and Usage Patterns](EXAMPLES.md)
4. Launch the [GUI](GUI.md)

---

## Getting Help

If you encounter issues:

1. Check this troubleshooting section
2. Search existing [GitHub Issues](https://github.com/xtekky/gpt4free/issues)
3. Join the [Discord community](https://discord.gg/gpt4free)
4. Create a new issue with:
   - Operating system
   - Python version
   - Error messages
   - Steps to reproduce

---

## System-Specific Notes

### ARM Architecture (Raspberry Pi, M1 Mac)

```bash
# Some dependencies may need special handling
pip install --no-binary :all: some-package

# Or use platform-specific wheels
pip install --platform=linux_aarch64 package-name
```

### Python 3.7 Compatibility

```bash
# Some features require Python 3.8+
# Upgrade Python if possible
sudo apt install python3.9
```

---

## See Also

- [Main API Documentation](API.md)
- [Provider-Specific Documentation](PROVIDERS.md)
- [Examples and Usage Patterns](EXAMPLES.md)
- [GUI Documentation](GUI.md)
