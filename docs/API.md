# GPT4Free API Documentation

## Overview

The `gpt4free` package provides a unified interface to access multiple AI language model providers through reverse-engineered APIs. This documentation covers the main API classes and methods available in the package.

## Table of Contents

- [Core Classes](#core-classes)
  - [Provider Enum](#provider-enum)
  - [Completion Class](#completion-class)
- [Response Models](#response-models)
- [Common Parameters](#common-parameters)

---

## Core Classes

### Provider Enum

The `Provider` enum represents the available AI service providers.

```python
from gpt4free import Provider

class Provider(Enum):
    """An enum representing different providers."""
    You = 'you'
    Poe = 'poe'
    ForeFront = 'fore_front'
    Theb = 'theb'
    CoCalc = 'cocalc'
    UseLess = 'useless'
```

#### Available Providers

| Provider | Value | Model Support | Status |
|----------|-------|---------------|--------|
| `Provider.You` | `'you'` | GPT-3.5 with Internet access | ✅ Active |
| `Provider.Poe` | `'poe'` | GPT-4, GPT-3.5, Claude+, Claude-instant | ✅ Active |
| `Provider.ForeFront` | `'fore_front'` | GPT-4, GPT-3.5 | ✅ Active |
| `Provider.Theb` | `'theb'` | GPT-3.5 | ✅ Active |
| `Provider.CoCalc` | `'cocalc'` | GPT-based chatbot | ✅ Active |
| `Provider.UseLess` | `'useless'` | GPT-3.5-turbo | ✅ Active |

---

### Completion Class

The `Completion` class provides a unified interface to interact with all supported providers.

#### Method: `create()`

Creates a completion request to the specified provider.

**Signature:**

```python
@staticmethod
def create(provider: Provider, prompt: str, **kwargs) -> str
```

**Parameters:**

- `provider` (Provider): An enum representing the provider to use
- `prompt` (str): The input text/question provided by the user
- `**kwargs`: Additional keyword arguments specific to each provider (see [Provider-Specific Parameters](#provider-specific-parameters))

**Returns:**

- `str`: The text response from the AI model

**Raises:**

- `Exception`: If the provider does not exist

**Example:**

```python
from gpt4free import Completion, Provider

# Simple completion request
response = Completion.create(
    provider=Provider.You,
    prompt="What is the capital of France?"
)
print(response)
```

---

## Provider-Specific Parameters

Different providers accept different optional parameters. Here's a breakdown:

### You Provider

```python
Completion.create(
    provider=Provider.You,
    prompt="Your question here",
    proxy="proxy_address:port"  # Optional
)
```

**Additional Parameters:**
- `page` (int, default=1): Page number for pagination
- `count` (int, default=10): Number of results
- `safe_search` (str, default='Moderate'): Safe search setting
- `on_shopping_page` (bool, default=False): Shopping context
- `mkt` (str): Market/locale setting
- `response_filter` (str): Filter for response types
- `domain` (str, default='youchat'): Domain to use
- `query_trace_id` (str): Trace ID for the query
- `chat` (list): Chat history
- `include_links` (bool, default=False): Include search links
- `detailed` (bool, default=False): Include detailed information
- `debug` (bool, default=False): Enable debug mode
- `proxy` (str, optional): HTTP/HTTPS proxy

### Poe Provider

```python
Completion.create(
    provider=Provider.Poe,
    prompt="Your question here",
    model="gpt-4",              # Optional, default="gpt-4"
    token="your_auth_token",    # Required
    proxy="proxy_address:port"  # Optional
)
```

**Additional Parameters:**
- `model` (str): Model to use (gpt-4, ChatGPT, Claude+, Claude-instant, Sage, Dragonfly, NeevaAI)
- `token` (str): Authentication token (required)
- `custom_model` (str): Custom bot model handle
- `proxy` (str, optional): HTTP/HTTPS proxy

### ForeFront Provider

```python
Completion.create(
    provider=Provider.ForeFront,
    prompt="Your question here",
    token="your_auth_token",    # Required
    model="gpt-4",              # Optional
    proxy="proxy_address:port"  # Optional
)
```

**Additional Parameters:**
- `token` (str): Authentication token (required)
- `chat_id` (str, optional): Chat session ID
- `action_type` (str, default='new'): Action type
- `default_persona` (str): Persona ID
- `model` (str, default='gpt-4'): Model to use
- `proxy` (str, optional): HTTP/HTTPS proxy

### Theb Provider

```python
Completion.create(
    provider=Provider.Theb,
    prompt="Your question here",
    proxy="proxy_address:port"  # Optional
)
```

**Additional Parameters:**
- `proxy` (str, optional): HTTP/HTTPS proxy

### CoCalc Provider

```python
Completion.create(
    provider=Provider.CoCalc,
    prompt="Your question here",
    cookie_input="your_cookie"  # Required
)
```

**Additional Parameters:**
- `cookie_input` (str): Authentication cookie (required)

### UseLess Provider

```python
Completion.create(
    provider=Provider.UseLess,
    prompt="Your question here",
    systemMessage="You are a helpful assistant",  # Optional
    parentMessageId="",         # Optional
    presence_penalty=1.0,       # Optional
    temperature=1.0,            # Optional
    model="gpt-3.5-turbo"       # Optional
)
```

**Additional Parameters:**
- `systemMessage` (str, default="You are a helpful assistant"): System prompt
- `parentMessageId` (str): Parent message ID for conversation context
- `presence_penalty` (float, default=1.0): Presence penalty
- `temperature` (float, default=1.0): Sampling temperature
- `model` (str, default="gpt-3.5-turbo"): Model identifier

---

## Response Models

### Standard Response

Most providers return a string response. However, when using provider-specific classes directly, you may receive structured response objects.

### PoeResponse

```python
class PoeResponse(BaseModel):
    id: int
    object: str
    created: int
    model: str
    choices: List[Choice]
    usage: Usage
    text: str
```

### ForeFrontResponse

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

### YouResponse

```python
class PoeResponse(BaseModel):
    text: Optional[str] = None
    links: List[str] = []
    extra: Dict[str, Any] = {}
```

### CoCalcResponse

```python
class CoCalcResponse(BaseModel):
    text: str
    status: bool
```

### Choice Model

```python
class Choice(BaseModel):
    text: str
    index: int
    logprobs: Any
    finish_reason: str
```

### Usage Model

```python
class Usage(BaseModel):
    prompt_tokens: int
    completion_tokens: int
    total_tokens: int
```

---

## Common Parameters

### Proxy Support

Most providers support HTTP/HTTPS proxy connections. Use the format:

```python
proxy = "ip_address:port"
# or
proxy = "username:password@ip_address:port"
```

### Model Selection

Different providers support different models:

| Provider | Supported Models |
|----------|------------------|
| ForeFront | gpt-4, gpt-3.5-turbo |
| Poe | gpt-4, ChatGPT, Claude+, Claude-instant, Sage, Dragonfly, NeevaAI |
| You | GPT-3.5 (with internet access) |
| Theb | GPT-3.5 |
| CoCalc | GPT-based chatbot |
| UseLess | gpt-3.5-turbo |

---

## Error Handling

The API may raise exceptions in the following cases:

1. **Invalid Provider**: When a provider enum value is invalid
2. **Missing Authentication**: When required tokens/cookies are not provided
3. **Network Errors**: When requests fail due to connectivity issues
4. **Rate Limiting**: When API rate limits are exceeded

**Example with Error Handling:**

```python
from gpt4free import Completion, Provider

try:
    response = Completion.create(
        provider=Provider.Theb,
        prompt="Explain quantum computing"
    )
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

---

## Best Practices

1. **Use Appropriate Providers**: Choose providers based on your needs:
   - **GPT-4 access**: Use `Provider.Poe` or `Provider.ForeFront`
   - **Internet-enabled responses**: Use `Provider.You`
   - **Simple queries**: Use `Provider.Theb` or `Provider.UseLess`

2. **Handle Rate Limits**: Implement retry logic and respect rate limits

3. **Secure Credentials**: Store tokens and cookies securely, never in source code

4. **Proxy Usage**: Use proxies to avoid IP-based rate limiting

5. **Error Handling**: Always wrap API calls in try-except blocks

---

## Rate Limiting

Different providers have different rate limits:

- **Theb**: Moderate rate limits, suitable for regular usage
- **You**: Good rate limits with internet access
- **ForeFront**: Requires account creation, moderate limits
- **Poe**: Depends on account type and model selected
- **CoCalc**: Requires valid session cookie
- **UseLess**: Generally permissive

Implement exponential backoff for retries:

```python
import time

def retry_completion(provider, prompt, max_retries=3):
    for i in range(max_retries):
        try:
            return Completion.create(provider=provider, prompt=prompt)
        except Exception as e:
            if i == max_retries - 1:
                raise
            time.sleep(2 ** i)  # Exponential backoff
```

---

## See Also

- [Provider-Specific Documentation](PROVIDERS.md)
- [Examples and Usage Patterns](EXAMPLES.md)
- [Installation Guide](INSTALLATION.md)
- [GUI Documentation](GUI.md)
