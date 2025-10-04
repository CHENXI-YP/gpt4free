# Provider-Specific Documentation

This document provides detailed information about each provider's API, including classes, methods, authentication requirements, and advanced usage patterns.

## Table of Contents

- [Theb Provider](#theb-provider)
- [You Provider](#you-provider)
- [ForeFront Provider](#forefront-provider)
- [Quora/Poe Provider](#quorapoe-provider)
- [UseLess Provider](#useless-provider)
- [CoCalc Provider](#cocalc-provider)

---

## Theb Provider

### Overview

The Theb provider offers access to GPT-3.5 through a streaming interface. It's one of the simplest providers to use, requiring no authentication.

### Import

```python
from gpt4free import theb
```

### Classes

#### `theb.Completion`

Main class for generating completions.

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(prompt: str, proxy: Optional[str] = None) -> Generator[str, None, None]
```

**Parameters:**

- `prompt` (str): The input text/question
- `proxy` (Optional[str]): HTTP proxy in format `ip:port`

**Returns:**

- `Generator[str, None, None]`: A generator yielding response chunks

**Example:**

```python
from gpt4free import theb

# Basic usage - streaming response
for chunk in theb.Completion.create(prompt="What is Python?"):
    print(chunk, end='', flush=True)

# Get complete response
response = ''.join(theb.Completion.create(prompt="Explain AI"))
print(response)

# With proxy
for chunk in theb.Completion.create(
    prompt="Hello", 
    proxy="127.0.0.1:8080"
):
    print(chunk, end='')
```

##### Method: `get_response()`

**Signature:**

```python
@staticmethod
def get_response(prompt: str, proxy: Optional[str] = None) -> str
```

**Parameters:**

- `prompt` (str): The input text/question
- `proxy` (Optional[str]): HTTP proxy

**Returns:**

- `str`: Complete response text

**Example:**

```python
from gpt4free import theb

response = theb.Completion.get_response(
    prompt="What is machine learning?",
    proxy=None
)
print(response)
```

### Features

- ✅ No authentication required
- ✅ Streaming responses
- ✅ Proxy support
- ✅ Conversation continuity (maintains last message ID)
- ❌ No GPT-4 support

### Technical Details

- **Endpoint**: `https://chatbot.theb.ai/api/chat-process`
- **Method**: POST
- **Response Format**: Streaming JSON chunks
- **Rate Limits**: Moderate, suitable for regular use

---

## You Provider

### Overview

The You provider offers GPT-3.5 with internet access, making it ideal for queries requiring current information or web search capabilities.

### Import

```python
from gpt4free import you
```

### Classes

#### `you.Completion`

Main class for generating completions with internet access.

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(
    prompt: str,
    page: int = 1,
    count: int = 10,
    safe_search: str = 'Moderate',
    on_shopping_page: bool = False,
    mkt: str = '',
    response_filter: str = 'WebPages,Translations,TimeZone,Computation,RelatedSearches',
    domain: str = 'youchat',
    query_trace_id: str = None,
    chat: list = None,
    include_links: bool = False,
    detailed: bool = False,
    debug: bool = False,
    proxy: Optional[str] = None,
) -> PoeResponse
```

**Parameters:**

- `prompt` (str): The input text/question
- `page` (int): Page number for pagination (default: 1)
- `count` (int): Number of results (default: 10)
- `safe_search` (str): Safe search level - 'Off', 'Moderate', 'Strict' (default: 'Moderate')
- `on_shopping_page` (bool): Enable shopping context (default: False)
- `mkt` (str): Market/locale code (e.g., 'en-US')
- `response_filter` (str): Comma-separated list of response types
- `domain` (str): Domain to use (default: 'youchat')
- `query_trace_id` (str): Custom trace ID for query tracking
- `chat` (list): List of previous chat messages for context
- `include_links` (bool): Include search result links (default: False)
- `detailed` (bool): Include detailed metadata (default: False)
- `debug` (bool): Enable debug output (default: False)
- `proxy` (Optional[str]): HTTP proxy

**Returns:**

- `PoeResponse`: Response object with text, links, and extra data

### Response Model

```python
class PoeResponse(BaseModel):
    text: Optional[str] = None
    links: List[str] = []
    extra: Dict[str, Any] = {}
```

**Examples:**

```python
from gpt4free import you

# Basic usage
result = you.Completion.create(prompt="What's the weather today?")
print(result.text)

# With internet search links
result = you.Completion.create(
    prompt="Latest news on AI",
    include_links=True
)
print(result.text)
print("Links:", result.links)

# With conversation history
chat_history = [
    {'question': 'What is Python?', 'answer': 'Python is a programming language.'},
    {'question': 'Who created it?', 'answer': 'Guido van Rossum created Python.'}
]
result = you.Completion.create(
    prompt="When was it created?",
    chat=chat_history
)
print(result.text)

# Detailed response with metadata
result = you.Completion.create(
    prompt="Quantum computing explanation",
    detailed=True,
    include_links=True
)
print("Response:", result.text)
print("Links:", result.links)
print("Extra data:", result.extra)

# With proxy
result = you.Completion.create(
    prompt="Hello",
    proxy="127.0.0.1:8080"
)
```

### Features

- ✅ Internet access for current information
- ✅ Web search integration
- ✅ Conversation history support
- ✅ Link extraction
- ✅ Detailed metadata
- ✅ Proxy support
- ❌ No GPT-4 support

### Technical Details

- **Endpoint**: `https://you.com/api/streamingSearch`
- **Method**: GET
- **Response Format**: Server-Sent Events (SSE)

---

## ForeFront Provider

### Overview

ForeFront provides access to both GPT-4 and GPT-3.5 models. Requires account creation but offers high-quality responses.

### Import

```python
from gpt4free import forefront
```

### Classes

#### `forefront.Account`

Handles account creation and management.

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(proxy: Optional[str] = None, logging: bool = False) -> str
```

**Parameters:**

- `proxy` (Optional[str]): HTTP proxy
- `logging` (bool): Enable logging output (default: False)

**Returns:**

- `str`: Authentication token

**Example:**

```python
from gpt4free import forefront

# Create a new account
token = forefront.Account.create(logging=True)
print(f"Token: {token}")

# With proxy
token = forefront.Account.create(
    proxy="127.0.0.1:8080",
    logging=False
)
```

#### `forefront.Completion`

Main class for generating completions.

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(
    token=None,
    chat_id=None,
    prompt='',
    action_type='new',
    default_persona='607e41fe-95be-497e-8e97-010a59b2e2c0',
    model='gpt-4',
    proxy=None
) -> ForeFrontResponse
```

**Parameters:**

- `token` (str): Authentication token (required)
- `chat_id` (str, optional): Chat session ID (auto-generated if not provided)
- `prompt` (str): The input text/question
- `action_type` (str): Action type (default: 'new')
- `default_persona` (str): Persona/character ID
- `model` (str): Model to use - 'gpt-4' or 'gpt-3.5-turbo' (default: 'gpt-4')
- `proxy` (Optional[str]): HTTP proxy

**Returns:**

- `ForeFrontResponse`: Response object with text and metadata

**Example:**

```python
from gpt4free import forefront

# Create account first
token = forefront.Account.create(logging=False)

# Generate completion
response = forefront.Completion.create(
    token=token,
    prompt="Explain quantum entanglement",
    model="gpt-4"
)
print(response.text)

# Continue conversation with same chat_id
chat_id = response.id
response2 = forefront.Completion.create(
    token=token,
    chat_id=chat_id,
    prompt="Can you explain that in simpler terms?",
    model="gpt-4"
)
print(response2.text)
```

#### `forefront.StreamingCompletion`

Streaming version of the Completion class.

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(
    token=None,
    chat_id=None,
    prompt='',
    action_type='new',
    default_persona='607e41fe-95be-497e-8e97-010a59b2e2c0',
    model='gpt-4',
    proxy=None
) -> Generator[ForeFrontResponse, None, None]
```

**Example:**

```python
from gpt4free import forefront

token = forefront.Account.create()

# Stream response
for chunk in forefront.StreamingCompletion.create(
    token=token,
    prompt="Write a short story",
    model="gpt-4"
):
    print(chunk.text, end='', flush=True)
```

### Response Model

```python
class ForeFrontResponse(BaseModel):
    id: str
    object: str
    created: int
    model: str
    choices: List[Choice]
    usage: Usage
    text: str
```

### Features

- ✅ GPT-4 support
- ✅ GPT-3.5 support
- ✅ Streaming responses
- ✅ Conversation continuity
- ✅ Custom personas
- ✅ Proxy support
- ⚠️ Requires account creation

### Technical Details

- **Endpoint**: `https://chat-server.tenant-forefront-default.knative.chi.coreweave.com/chat`
- **Method**: POST
- **Authentication**: Bearer token
- **Account Creation**: Automated with temporary email

---

## Quora/Poe Provider

### Overview

The Poe provider offers access to multiple AI models including GPT-4, GPT-3.5, Claude+, and Claude-instant through Quora's Poe platform.

### Import

```python
from gpt4free import quora
```

### Available Models

```python
MODELS = {
    'Sage': 'capybara',
    'GPT-4': 'beaver',
    'Claude+': 'a2_2',
    'Claude-instant': 'a2',
    'ChatGPT': 'chinchilla',
    'Dragonfly': 'nutria',
    'NeevaAI': 'hutia',
}
```

### Classes

#### `quora.Account`

Handles account creation and management.

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(
    proxy: Optional[str] = None,
    logging: bool = False,
    enable_bot_creation: bool = False,
) -> str
```

**Parameters:**

- `proxy` (Optional[str]): HTTP proxy
- `logging` (bool): Enable logging output
- `enable_bot_creation` (bool): Enable bot creation capability

**Returns:**

- `str`: Authentication token

**Example:**

```python
from gpt4free import quora

# Create account
token = quora.Account.create(
    logging=True,
    enable_bot_creation=True
)
```

##### Method: `delete()`

**Signature:**

```python
@staticmethod
def delete(token: str, proxy: Optional[str] = None)
```

**Parameters:**

- `token` (str): Authentication token
- `proxy` (Optional[str]): HTTP proxy

**Example:**

```python
from gpt4free import quora

token = "your_token_here"
quora.Account.delete(token)
```

#### `quora.Completion`

Main class for generating completions.

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(
    model: str = 'gpt-4',
    custom_model: str = None,
    prompt: str = 'hello world',
    token: str = '',
    proxy: Optional[str] = None,
) -> PoeResponse
```

**Parameters:**

- `model` (str): Model name (see MODELS dict)
- `custom_model` (str): Custom bot handle
- `prompt` (str): The input text/question
- `token` (str): Authentication token (required)
- `proxy` (Optional[str]): HTTP proxy

**Returns:**

- `PoeResponse`: Response object with text and metadata

**Example:**

```python
from gpt4free import quora

# Create account
token = quora.Account.create(logging=False)

# GPT-4 completion
response = quora.Completion.create(
    model='gpt-4',
    prompt='Explain relativity',
    token=token
)
print(response.text)

# Claude+ completion
response = quora.Completion.create(
    model='Claude+',
    prompt='Write a poem',
    token=token
)
print(response.text)

# Use custom bot
response = quora.Completion.create(
    custom_model='my_custom_bot',
    prompt='Hello',
    token=token
)
```

#### `quora.StreamingCompletion`

Streaming version for real-time responses.

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(
    model: str = 'gpt-4',
    custom_model: bool = None,
    prompt: str = 'hello world',
    token: str = '',
    proxy: Optional[str] = None,
) -> Generator[PoeResponse, None, None]
```

**Example:**

```python
from gpt4free import quora

token = quora.Account.create()

# Stream GPT-4 response
for chunk in quora.StreamingCompletion.create(
    model='gpt-4',
    prompt='Tell me a story',
    token=token
):
    print(chunk.text_new, end='', flush=True)
```

#### `quora.Model`

Create custom bots with specific system prompts.

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(
    token: str,
    model: str = 'gpt-3.5-turbo',
    system_prompt: str = 'You are ChatGPT a large language model. Answer as consisely as possible',
    description: str = 'gpt-3.5 language model',
    handle: str = None,
) -> ModelResponse
```

**Parameters:**

- `token` (str): Authentication token
- `model` (str): Base model to use
- `system_prompt` (str): Custom system prompt
- `description` (str): Bot description
- `handle` (str): Bot handle/name

**Returns:**

- `ModelResponse`: Response with bot details

**Example:**

```python
from gpt4free import quora

token = quora.Account.create(enable_bot_creation=True)

# Create custom bot
bot = quora.Model.create(
    token=token,
    model='gpt-3.5-turbo',
    system_prompt='You are a helpful coding assistant specialized in Python.',
    description='Python coding expert',
    handle='python_expert_bot'
)

print(f"Bot created: {bot.name}")
print(f"Bot ID: {bot.id}")
print(f"Daily limit: {bot.limit}")
```

#### `quora.Poe`

High-level interface with automatic cookie management.

**Constructor:**

```python
def __init__(
    self,
    model: str = 'ChatGPT',
    driver: str = 'firefox',
    download_driver: bool = False,
    driver_path: Optional[str] = None,
    cookie_path: str = './quora/cookie.json',
)
```

**Methods:**

##### `chat()`

```python
def chat(self, message: str, model: Optional[str] = None) -> str
```

**Example:**

```python
from gpt4free.quora import Poe

# Initialize with automatic cookie management
poe = Poe(model='ChatGPT', driver='firefox')

# Chat
response = poe.chat("What is machine learning?")
print(response)

# Use different model for specific query
response = poe.chat("Explain quantum computing", model='GPT-4')
print(response)
```

##### `create_bot()`

```python
def create_bot(
    self, 
    name: str, 
    /, 
    prompt: str = '', 
    base_model: str = 'ChatGPT', 
    description: str = ''
) -> None
```

##### `list_bots()`

```python
def list_bots(self) -> list
```

##### `delete_account()`

```python
def delete_account(self) -> None
```

**Example:**

```python
from gpt4free.quora import Poe

poe = Poe(model='ChatGPT')

# Create bot
poe.create_bot(
    'PythonHelper',
    prompt='You are a Python expert',
    base_model='ChatGPT',
    description='Python programming assistant'
)

# List bots
bots = poe.list_bots()
print(bots)

# Delete account
poe.delete_account()
```

### Features

- ✅ GPT-4 support
- ✅ Multiple model support (GPT-4, Claude+, etc.)
- ✅ Custom bot creation
- ✅ Streaming responses
- ✅ Conversation history
- ✅ Proxy support
- ⚠️ Requires account creation

### Technical Details

- **Endpoint**: `https://poe.com/api/gql_POST`
- **Method**: POST
- **Authentication**: Cookie-based (p-b token)
- **Account Creation**: Automated with temporary email

---

## UseLess Provider

### Overview

Simple provider for GPT-3.5-turbo access with conversation context support.

### Import

```python
from gpt4free import usesless
```

### Classes

#### `usesless.Completion`

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(
    systemMessage: str = "You are a helpful assistant",
    prompt: str = "",
    parentMessageId: str = "",
    presence_penalty: float = 1,
    temperature: float = 1,
    model: str = "gpt-3.5-turbo",
) -> dict
```

**Parameters:**

- `systemMessage` (str): System prompt/instructions
- `prompt` (str): User input
- `parentMessageId` (str): Parent message ID for conversation context
- `presence_penalty` (float): Presence penalty (0-2)
- `temperature` (float): Sampling temperature (0-2)
- `model` (str): Model identifier

**Returns:**

- `dict`: Response dictionary with text and metadata

**Example:**

```python
from gpt4free import usesless

# Basic completion
response = usesless.Completion.create(
    systemMessage="You are a helpful coding assistant",
    prompt="How do I reverse a list in Python?"
)
print(response['text'])

# With conversation context
response1 = usesless.Completion.create(
    prompt="What is Python?"
)
message_id = response1['id']

response2 = usesless.Completion.create(
    prompt="Tell me more about its history",
    parentMessageId=message_id
)
print(response2['text'])

# Adjust creativity
response = usesless.Completion.create(
    prompt="Write a creative story",
    temperature=1.8,
    presence_penalty=1.5
)
```

### Features

- ✅ GPT-3.5-turbo support
- ✅ Conversation context
- ✅ Adjustable temperature and penalties
- ✅ Custom system messages
- ❌ No streaming
- ❌ No GPT-4 support

### Technical Details

- **Endpoint**: `https://ai.usesless.com/api/chat-process`
- **Method**: POST
- **Response Format**: JSON

---

## CoCalc Provider

### Overview

Access to CoCalc's GPT-based chatbot. Requires a valid session cookie from CoCalc.

### Import

```python
from gpt4free import cocalc
```

### Classes

#### `cocalc.Completion`

##### Method: `create()`

**Signature:**

```python
@staticmethod
def create(prompt: str, cookie_input: str) -> CoCalcResponse
```

**Parameters:**

- `prompt` (str): The input text/question
- `cookie_input` (str): CoCalc session cookie (required)

**Returns:**

- `CoCalcResponse`: Response object with text and status

### Response Model

```python
class CoCalcResponse(BaseModel):
    text: str
    status: bool
```

**Example:**

```python
from gpt4free import cocalc

# Get cookie from your CoCalc session
cookie = "your_cocalc_cookie_here"

response = cocalc.Completion.create(
    prompt="Explain calculus",
    cookie_input=cookie
)

if response.status:
    print(response.text)
else:
    print("Request failed")
```

### Features

- ✅ GPT-based completions
- ✅ Specialized for mathematical/computational queries
- ⚠️ Requires valid CoCalc session cookie
- ❌ No streaming

### Technical Details

- **Endpoint**: `https://cocalc.com/api/v2/openai/chatgpt`
- **Method**: POST
- **Authentication**: Cookie-based

---

## Comparison Table

| Provider | GPT-4 | GPT-3.5 | Streaming | Auth Required | Internet Access | Proxy Support |
|----------|-------|---------|-----------|---------------|-----------------|---------------|
| Theb | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ |
| You | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ |
| ForeFront | ✅ | ✅ | ✅ | ✅ (auto) | ❌ | ✅ |
| Poe | ✅ | ✅ | ✅ | ✅ (auto) | ❌ | ✅ |
| UseLess | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| CoCalc | ❌ | ✅ | ❌ | ✅ (manual) | ❌ | ❌ |

---

## See Also

- [Main API Documentation](API.md)
- [Examples and Usage Patterns](EXAMPLES.md)
- [Installation Guide](INSTALLATION.md)
