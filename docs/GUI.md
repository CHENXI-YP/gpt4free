# GUI Documentation

This document provides comprehensive documentation for the GUI components of the gpt4free project.

## Table of Contents

- [Overview](#overview)
- [Streamlit GUI](#streamlit-gui)
- [Query Methods Module](#query-methods-module)
- [PyWebIO GUI](#pywebio-gui)
- [Installation and Setup](#installation-and-setup)

---

## Overview

The gpt4free project provides multiple GUI implementations to make it easy to interact with various AI providers through a user-friendly interface. The main GUI implementations are:

1. **Streamlit App** - Modern web-based interface
2. **Streamlit Chat App** - Chat-focused interface with conversation history
3. **PyWebIO GUI** - Alternative web interface using PyWebIO

---

## Streamlit GUI

### Overview

The Streamlit GUI provides a modern, web-based interface for interacting with multiple AI providers.

### Files

- `gui/streamlit_app.py` - Main Streamlit application
- `gui/streamlit_chat_app.py` - Chat-focused Streamlit application

### Running the Streamlit GUI

```bash
# Navigate to the project root
cd /path/to/gpt4free

# Copy the streamlit app to the root (if needed)
cp gui/streamlit_app.py .

# Run the app
streamlit run streamlit_app.py

# Or using Python module syntax
python3 -m streamlit run streamlit_app.py
```

### Features

- 🎨 Modern, clean interface
- 🔄 Multiple provider support
- 💬 Real-time response streaming
- 🌐 Proxy support
- 📝 Conversation history
- ⚙️ Customizable settings

### Usage

1. **Select Provider**: Choose from available providers (Forefront, Poe, Theb, You, etc.)
2. **Enter Proxy** (Optional): Add proxy if needed
3. **Enter Question**: Type your question or prompt
4. **Get Response**: Click submit to get AI-generated response
5. **View History**: See previous conversations

### Configuration

The Streamlit app can be configured through `streamlit_config.toml`:

```toml
[theme]
primaryColor = "#F63366"
backgroundColor = "#FFFFFF"
secondaryBackgroundColor = "#F0F2F6"
textColor = "#262730"
font = "sans serif"

[server]
port = 8501
address = "localhost"
```

---

## Query Methods Module

### Overview

The `query_methods.py` module provides a unified interface for querying different AI providers with automatic fallback and error handling.

### Location

```
gui/query_methods.py
```

### Functions

#### `query_forefront()`

Query the ForeFront provider for GPT-4 responses.

**Signature:**

```python
def query_forefront(question: str, proxy: Optional[str] = None) -> str
```

**Parameters:**

- `question` (str): The user's question or prompt
- `proxy` (Optional[str]): HTTP proxy address

**Returns:**

- `str`: AI-generated response

**Example:**

```python
from gui.query_methods import query_forefront

response = query_forefront("What is quantum computing?")
print(response)

# With proxy
response = query_forefront(
    "Explain AI", 
    proxy="127.0.0.1:8080"
)
```

#### `query_quora()`

Query the Poe (Quora) provider.

**Signature:**

```python
def query_quora(question: str, proxy: Optional[str] = None) -> str
```

**Parameters:**

- `question` (str): The user's question or prompt
- `proxy` (Optional[str]): HTTP proxy address

**Returns:**

- `str`: AI-generated response

**Example:**

```python
from gui.query_methods import query_quora

response = query_quora("What is machine learning?")
print(response)
```

#### `query_theb()`

Query the Theb provider for GPT-3.5 responses.

**Signature:**

```python
def query_theb(question: str, proxy: Optional[str] = None) -> str
```

**Parameters:**

- `question` (str): The user's question or prompt
- `proxy` (Optional[str]): HTTP proxy address

**Returns:**

- `str`: AI-generated response

**Example:**

```python
from gui.query_methods import query_theb

response = query_theb("Hello, how are you?")
print(response)
```

#### `query_you()`

Query the You provider for responses with internet access.

**Signature:**

```python
def query_you(question: str, proxy: Optional[str] = None) -> str
```

**Parameters:**

- `question` (str): The user's question or prompt
- `proxy` (Optional[str]): HTTP proxy address

**Returns:**

- `str`: AI-generated response

**Example:**

```python
from gui.query_methods import query_you

response = query_you("What's the latest news on AI?")
print(response)
```

#### `query()`

Main query function with automatic provider selection and fallback.

**Signature:**

```python
def query(
    user_input: str, 
    selected_method: str = "Random", 
    proxy: Optional[str] = None
) -> str
```

**Parameters:**

- `user_input` (str): The user's question or prompt
- `selected_method` (str): Provider to use or "Random" for automatic selection
- `proxy` (Optional[str]): HTTP proxy address

**Returns:**

- `str`: AI-generated response

**Available Methods:**

- `"Random"` - Automatically selects a working provider
- `"Forefront"` - Use ForeFront (GPT-4)
- `"Poe"` - Use Poe/Quora (GPT-4, Claude+)
- `"Theb"` - Use Theb (GPT-3.5)
- `"You"` - Use You (GPT-3.5 with internet)

**Example:**

```python
from gui.query_methods import query

# Automatic provider selection
response = query("What is Python?")
print(response)

# Specific provider
response = query(
    "Explain quantum physics", 
    selected_method="Forefront"
)
print(response)

# With proxy
response = query(
    "Hello", 
    selected_method="Theb",
    proxy="127.0.0.1:8080"
)
print(response)
```

### Error Handling

The `query()` function includes automatic error handling and fallback logic:

1. If a specific provider is selected and fails, it returns an error message
2. If "Random" is selected, it tries different providers until one succeeds
3. Returns user-friendly error messages on failure

**Example:**

```python
from gui.query_methods import query

# Automatic fallback if first provider fails
response = query("Tell me a joke", selected_method="Random")

# This will always work as it tries all available providers
if "Sorry, some error occurred" in response:
    print("All providers failed")
else:
    print(response)
```

### Available Query Methods Dictionary

```python
avail_query_methods = {
    "Forefront": query_forefront,
    "Poe": query_quora,
    "Theb": query_theb,
    "You": query_you,
}
```

This dictionary maps provider names to their query functions, making it easy to add or remove providers.

---

## PyWebIO GUI

### Overview

An alternative web-based GUI using the PyWebIO framework.

### Location

```
gui/pywebio-gui/pywebio-usesless.py
```

### Running the PyWebIO GUI

```bash
# Navigate to the GUI directory
cd gui/pywebio-gui

# Run the PyWebIO app
python3 pywebio-usesless.py
```

### Features

- 🌐 Web-based interface
- 📱 Mobile-friendly
- 🎯 Simple and lightweight
- ⚡ Fast response times

### Usage

1. Open the provided URL in your browser
2. Enter your question in the input field
3. Submit and view the response
4. Continue with follow-up questions

---

## Installation and Setup

### Prerequisites

```bash
# Install required packages
pip install streamlit==1.21.0
pip install pywebio
pip install -r requirements.txt
```

### Basic Setup

```bash
# Clone the repository
git clone https://github.com/xtekky/gpt4free.git
cd gpt4free

# Install dependencies
pip3 install -r requirements.txt

# Run Streamlit GUI
cp gui/streamlit_app.py .
streamlit run streamlit_app.py
```

### Docker Setup

```bash
# Build Docker image
docker build -t gpt4free:latest .

# Run container
docker run -p 8501:8501 gpt4free:latest

# Access at http://localhost:8501
```

### Docker Compose

```bash
# Start services
docker-compose up --build -d

# Stop services
docker-compose down
```

---

## Customization

### Adding New Providers

To add a new provider to the GUI:

1. **Create query function** in `query_methods.py`:

```python
def query_newprovider(question: str, proxy: Optional[str] = None) -> str:
    try:
        from gpt4free import newprovider
        return newprovider.Completion.create(prompt=question, proxy=proxy)
    except Exception as e:
        return f'An error occurred: {e}'
```

2. **Add to methods dictionary**:

```python
avail_query_methods = {
    "Forefront": query_forefront,
    "Poe": query_quora,
    "Theb": query_theb,
    "You": query_you,
    "NewProvider": query_newprovider,  # Add here
}
```

3. **Update Streamlit UI** to include the new provider in the selection dropdown

### Customizing Streamlit Theme

Create `.streamlit/config.toml`:

```toml
[theme]
primaryColor = "#FF4B4B"
backgroundColor = "#0E1117"
secondaryBackgroundColor = "#262730"
textColor = "#FAFAFA"
font = "sans serif"

[server]
headless = true
port = 8501
enableCORS = false
enableXsrfProtection = true
```

### Environment Variables

```bash
# Set default provider
export GPT4FREE_DEFAULT_PROVIDER="Forefront"

# Set proxy
export GPT4FREE_PROXY="127.0.0.1:8080"

# Set logging level
export GPT4FREE_LOG_LEVEL="INFO"
```

---

## GUI Components Architecture

### Streamlit App Structure

```
streamlit_app.py
├── Import Dependencies
├── Initialize Session State
├── Sidebar Configuration
│   ├── Provider Selection
│   ├── Proxy Settings
│   └── Advanced Options
├── Main Interface
│   ├── Input Form
│   ├── Submit Button
│   └── Response Display
└── History Management
    ├── Save Conversations
    └── Display Previous Chats
```

### Query Methods Module Structure

```
query_methods.py
├── Individual Query Functions
│   ├── query_forefront()
│   ├── query_quora()
│   ├── query_theb()
│   └── query_you()
├── Provider Registry
│   └── avail_query_methods
└── Unified Query Function
    ├── Provider Selection
    ├── Error Handling
    └── Automatic Fallback
```

---

## Troubleshooting

### Common Issues

#### Port Already in Use

```bash
# Change port
streamlit run streamlit_app.py --server.port 8502
```

#### Missing Dependencies

```bash
# Reinstall dependencies
pip3 install -r requirements.txt --upgrade
```

#### Provider Errors

```python
# Use Random selection for automatic fallback
from gui.query_methods import query

response = query("Your question", selected_method="Random")
```

#### Proxy Issues

```python
# Test proxy connection first
import requests

proxies = {
    'http': 'http://127.0.0.1:8080',
    'https': 'http://127.0.0.1:8080'
}

try:
    response = requests.get('https://api.ipify.org', proxies=proxies)
    print(f"Proxy working: {response.text}")
except:
    print("Proxy connection failed")
```

---

## Advanced Features

### Custom Streamlit Components

Create custom components for enhanced functionality:

```python
import streamlit as st
from streamlit_chat import message

# Display chat messages
message("Hello!", is_user=True)
message("Hi there! How can I help?", is_user=False)
```

### Session State Management

```python
import streamlit as st

# Initialize session state
if 'history' not in st.session_state:
    st.session_state.history = []

# Add to history
st.session_state.history.append({
    'question': question,
    'answer': response,
    'timestamp': datetime.now()
})
```

### Export Conversations

```python
import json

def export_conversation(history, filename='conversation.json'):
    with open(filename, 'w') as f:
        json.dump(history, f, indent=2, default=str)
    return filename

# Usage in Streamlit
if st.button("Export Conversation"):
    filename = export_conversation(st.session_state.history)
    st.success(f"Exported to {filename}")
```

---

## API Integration

### Using GUI Components Programmatically

```python
import sys
import os
sys.path.append(os.path.join(os.path.dirname(__file__), os.path.pardir))

from gui.query_methods import query, avail_query_methods

# Use with your own application
def get_ai_response(user_question, provider="Random"):
    return query(user_question, selected_method=provider)

# Example
response = get_ai_response("What is Python?", provider="You")
print(response)
```

---

## Performance Optimization

### Caching Responses

```python
import streamlit as st
from functools import lru_cache

@st.cache_data(ttl=3600)
def cached_query(question, provider):
    return query(question, selected_method=provider)

# Usage
response = cached_query("Common question", "Theb")
```

### Async Requests

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

def async_query_multiple(questions, provider="Random"):
    with ThreadPoolExecutor() as executor:
        futures = [
            executor.submit(query, q, provider) 
            for q in questions
        ]
        results = [f.result() for f in futures]
    return results

# Query multiple questions in parallel
questions = ["What is AI?", "What is ML?", "What is DL?"]
responses = async_query_multiple(questions)
```

---

## See Also

- [Main API Documentation](API.md)
- [Provider-Specific Documentation](PROVIDERS.md)
- [Examples and Usage Patterns](EXAMPLES.md)
- [Installation Guide](INSTALLATION.md)
