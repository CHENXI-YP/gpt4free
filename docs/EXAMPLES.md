# Examples and Usage Patterns

Comprehensive examples demonstrating how to use the gpt4free library for various use cases.

## Table of Contents

- [Basic Usage](#basic-usage)
- [Provider-Specific Examples](#provider-specific-examples)
- [Advanced Patterns](#advanced-patterns)
- [Real-World Applications](#real-world-applications)
- [Best Practices](#best-practices)
- [Error Handling](#error-handling)

---

## Basic Usage

### Simple Question and Answer

The most basic use case - asking a simple question.

```python
from gpt4free import Completion, Provider

# Using Theb provider (no authentication needed)
response = Completion.create(
    provider=Provider.Theb,
    prompt="What is the capital of France?"
)
print(response)
# Output: The capital of France is Paris.
```

### Using Different Providers

```python
from gpt4free import Completion, Provider

providers_to_test = [
    Provider.Theb,
    Provider.You,
]

question = "Explain machine learning in one sentence."

for provider in providers_to_test:
    try:
        print(f"\n--- {provider.value} ---")
        response = Completion.create(
            provider=provider,
            prompt=question
        )
        print(response)
    except Exception as e:
        print(f"Error with {provider.value}: {e}")
```

### Streaming Responses

Get real-time streaming responses for better user experience.

```python
from gpt4free import theb

prompt = "Write a short story about a robot learning to feel emotions."

print("Response: ", end='', flush=True)
for chunk in theb.Completion.create(prompt=prompt):
    print(chunk, end='', flush=True)
print()  # New line at the end
```

---

## Provider-Specific Examples

### Theb Provider Examples

#### Basic Streaming

```python
from gpt4free import theb

# Simple streaming response
for token in theb.Completion.create(prompt="Hello, how are you?"):
    print(token, end='', flush=True)
```

#### Complete Response

```python
from gpt4free import theb

# Get complete response at once
response = theb.Completion.get_response(
    prompt="Explain quantum computing",
    proxy=None
)
print(response)
```

#### With Proxy

```python
from gpt4free import theb

# Using a proxy
response = ''.join(theb.Completion.create(
    prompt="What is Python?",
    proxy="127.0.0.1:8080"
))
print(response)
```

### You Provider Examples

#### Basic Usage

```python
from gpt4free import you

# Simple question
result = you.Completion.create(prompt="What's the weather like today?")
print(result.text)
```

#### With Search Links

```python
from gpt4free import you

# Get response with internet search links
result = you.Completion.create(
    prompt="Latest developments in artificial intelligence",
    include_links=True
)

print("Response:", result.text)
print("\nSources:")
for link in result.links[:5]:  # Show first 5 links
    print(f"- {link.get('url', 'N/A')}: {link.get('title', 'N/A')}")
```

#### Detailed Response with Metadata

```python
from gpt4free import you

result = you.Completion.create(
    prompt="Explain blockchain technology",
    detailed=True,
    include_links=True
)

print("Main Response:", result.text)
print("\nDetailed Information:")
print(f"Search Results: {len(result.extra.get('youChatSerpResults', []))}")
print(f"Links: {len(result.links)}")
```

#### Conversation with History

```python
from gpt4free import you

# Build conversation history
conversation = []

# First question
response1 = you.Completion.create(
    prompt="What is Python?",
    chat=conversation
)
print(f"Q1: What is Python?\nA1: {response1.text}\n")

# Add to history
conversation.append({
    'question': 'What is Python?',
    'answer': response1.text
})

# Follow-up question
response2 = you.Completion.create(
    prompt="What are its main features?",
    chat=conversation
)
print(f"Q2: What are its main features?\nA2: {response2.text}\n")

# Add to history
conversation.append({
    'question': 'What are its main features?',
    'answer': response2.text
})

# Another follow-up
response3 = you.Completion.create(
    prompt="Can you give me a code example?",
    chat=conversation
)
print(f"Q3: Can you give me a code example?\nA3: {response3.text}")
```

### ForeFront Provider Examples

#### Account Creation and Usage

```python
from gpt4free import forefront

# Create account (automated)
print("Creating ForeFront account...")
token = forefront.Account.create(logging=True)
print(f"Account created! Token: {token[:20]}...")

# Use GPT-4
response = forefront.Completion.create(
    token=token,
    prompt="Explain the theory of relativity",
    model="gpt-4"
)
print(response.text)
```

#### Conversation with GPT-4

```python
from gpt4free import forefront

# Create account
token = forefront.Account.create(logging=False)

# Start conversation
response1 = forefront.Completion.create(
    token=token,
    prompt="What is quantum entanglement?",
    model="gpt-4"
)
print(f"AI: {response1.text}\n")

# Continue with same chat_id
chat_id = response1.id
response2 = forefront.Completion.create(
    token=token,
    chat_id=chat_id,
    prompt="Can you explain it with a simple analogy?",
    model="gpt-4"
)
print(f"AI: {response2.text}\n")

response3 = forefront.Completion.create(
    token=token,
    chat_id=chat_id,
    prompt="What are the practical applications?",
    model="gpt-4"
)
print(f"AI: {response3.text}")
```

#### Streaming GPT-4 Response

```python
from gpt4free import forefront

token = forefront.Account.create()

print("AI: ", end='', flush=True)
for chunk in forefront.StreamingCompletion.create(
    token=token,
    prompt="Write a haiku about programming",
    model="gpt-4"
):
    print(chunk.text, end='', flush=True)
print()
```

### Poe/Quora Provider Examples

#### Using Different Models

```python
from gpt4free import quora

# Create account
token = quora.Account.create(logging=False)

models = ['ChatGPT', 'GPT-4', 'Claude+', 'Claude-instant']
prompt = "What is the meaning of life?"

for model in models:
    print(f"\n--- {model} ---")
    try:
        response = quora.Completion.create(
            model=model,
            prompt=prompt,
            token=token
        )
        print(response.text)
    except Exception as e:
        print(f"Error: {e}")
```

#### Creating Custom Bots

```python
from gpt4free import quora

# Create account with bot creation enabled
token = quora.Account.create(
    logging=True,
    enable_bot_creation=True
)

# Create a custom bot
bot = quora.Model.create(
    token=token,
    model='gpt-3.5-turbo',
    system_prompt='You are a helpful Python programming expert. Always provide code examples with explanations.',
    description='Python programming assistant',
    handle='python_expert_123'
)

print(f"Bot created: {bot.name}")
print(f"Bot ID: {bot.id}")

# Use the custom bot
response = quora.Completion.create(
    custom_model='python_expert_123',
    prompt='How do I read a CSV file in Python?',
    token=token
)
print(response.text)
```

#### High-Level Poe Interface

```python
from gpt4free.quora import Poe

# Initialize (handles cookies automatically)
poe = Poe(model='ChatGPT', driver='firefox')

# Simple chat
response = poe.chat("What is artificial intelligence?")
print(response)

# Use different model for specific query
response = poe.chat(
    "Explain quantum computing",
    model='GPT-4'
)
print(response)

# Create a custom bot
poe.create_bot(
    'MathTutor',
    prompt='You are a patient math tutor who explains concepts clearly.',
    base_model='ChatGPT',
    description='Math tutoring assistant'
)

# List all bots
bots = poe.list_bots()
print(f"Available bots: {bots}")
```

### UseLess Provider Examples

#### Basic Completion

```python
from gpt4free import usesless

response = usesless.Completion.create(
    systemMessage="You are a helpful assistant",
    prompt="What is machine learning?"
)
print(response['text'])
```

#### Conversation with Context

```python
from gpt4free import usesless

# First message
response1 = usesless.Completion.create(
    systemMessage="You are a knowledgeable historian",
    prompt="Tell me about the Roman Empire"
)
print(f"Q: Tell me about the Roman Empire")
print(f"A: {response1['text']}\n")

# Follow-up with context
message_id = response1.get('id', '')
response2 = usesless.Completion.create(
    systemMessage="You are a knowledgeable historian",
    prompt="What were its greatest achievements?",
    parentMessageId=message_id
)
print(f"Q: What were its greatest achievements?")
print(f"A: {response2['text']}")
```

#### Adjusting Creativity

```python
from gpt4free import usesless

# Conservative (more factual)
response = usesless.Completion.create(
    prompt="Explain photosynthesis",
    temperature=0.3,
    presence_penalty=0.5
)
print("Conservative response:", response['text'])

# Creative (more varied)
response = usesless.Completion.create(
    prompt="Write a creative story opening",
    temperature=1.8,
    presence_penalty=1.5
)
print("Creative response:", response['text'])
```

### CoCalc Provider Examples

```python
from gpt4free import cocalc

# You need a valid CoCalc session cookie
cookie = "your_cocalc_session_cookie_here"

# Mathematical query
response = cocalc.Completion.create(
    prompt="Explain the Pythagorean theorem",
    cookie_input=cookie
)

if response.status:
    print(response.text)
else:
    print("Request failed")

# Computational query
response = cocalc.Completion.create(
    prompt="Calculate the derivative of x^2 + 3x + 5",
    cookie_input=cookie
)
print(response.text)
```

---

## Advanced Patterns

### Provider Fallback System

Automatically try multiple providers until one succeeds.

```python
from gpt4free import Completion, Provider
import time

def query_with_fallback(prompt, providers=None, max_retries=3):
    """Try multiple providers with fallback"""
    if providers is None:
        providers = [Provider.Theb, Provider.You]
    
    for provider in providers:
        for attempt in range(max_retries):
            try:
                print(f"Trying {provider.value} (attempt {attempt + 1})...")
                response = Completion.create(
                    provider=provider,
                    prompt=prompt
                )
                print(f"Success with {provider.value}!")
                return response
            except Exception as e:
                print(f"Failed: {e}")
                if attempt < max_retries - 1:
                    time.sleep(2 ** attempt)  # Exponential backoff
    
    raise Exception("All providers failed")

# Usage
response = query_with_fallback("What is the speed of light?")
print(response)
```

### Batch Processing

Process multiple questions efficiently.

```python
from gpt4free import Completion, Provider
from concurrent.futures import ThreadPoolExecutor, as_completed

def process_question(question):
    """Process a single question"""
    try:
        response = Completion.create(
            provider=Provider.Theb,
            prompt=question
        )
        return {'question': question, 'answer': response, 'status': 'success'}
    except Exception as e:
        return {'question': question, 'error': str(e), 'status': 'failed'}

# Batch of questions
questions = [
    "What is Python?",
    "Explain machine learning",
    "What is quantum computing?",
    "Define artificial intelligence",
    "What is blockchain?"
]

# Process in parallel
results = []
with ThreadPoolExecutor(max_workers=3) as executor:
    futures = {executor.submit(process_question, q): q for q in questions}
    
    for future in as_completed(futures):
        result = future.result()
        results.append(result)
        if result['status'] == 'success':
            print(f"Q: {result['question']}")
            print(f"A: {result['answer'][:100]}...\n")

print(f"Processed {len(results)} questions")
print(f"Successful: {sum(1 for r in results if r['status'] == 'success')}")
```

### Response Caching

Cache responses to avoid redundant API calls.

```python
from gpt4free import Completion, Provider
import json
import hashlib
from pathlib import Path

class ResponseCache:
    def __init__(self, cache_file='response_cache.json'):
        self.cache_file = Path(cache_file)
        self.cache = self._load_cache()
    
    def _load_cache(self):
        if self.cache_file.exists():
            with open(self.cache_file, 'r') as f:
                return json.load(f)
        return {}
    
    def _save_cache(self):
        with open(self.cache_file, 'w') as f:
            json.dump(self.cache, f, indent=2)
    
    def _get_key(self, provider, prompt):
        return hashlib.md5(f"{provider.value}:{prompt}".encode()).hexdigest()
    
    def get(self, provider, prompt):
        key = self._get_key(provider, prompt)
        return self.cache.get(key)
    
    def set(self, provider, prompt, response):
        key = self._get_key(provider, prompt)
        self.cache[key] = response
        self._save_cache()

# Usage
cache = ResponseCache()

def cached_completion(provider, prompt):
    # Check cache first
    cached = cache.get(provider, prompt)
    if cached:
        print("[From cache]")
        return cached
    
    # Get from API
    print("[From API]")
    response = Completion.create(provider=provider, prompt=prompt)
    cache.set(provider, prompt, response)
    return response

# First call - from API
response1 = cached_completion(Provider.Theb, "What is Python?")
print(response1)

# Second call - from cache
response2 = cached_completion(Provider.Theb, "What is Python?")
print(response2)
```

### Rate Limiting

Implement rate limiting to avoid overwhelming providers.

```python
from gpt4free import Completion, Provider
import time
from collections import deque

class RateLimiter:
    def __init__(self, max_requests=10, time_window=60):
        self.max_requests = max_requests
        self.time_window = time_window
        self.requests = deque()
    
    def wait_if_needed(self):
        now = time.time()
        
        # Remove old requests outside time window
        while self.requests and self.requests[0] < now - self.time_window:
            self.requests.popleft()
        
        # Wait if at limit
        if len(self.requests) >= self.max_requests:
            sleep_time = self.requests[0] + self.time_window - now
            if sleep_time > 0:
                print(f"Rate limit reached. Waiting {sleep_time:.1f}s...")
                time.sleep(sleep_time)
                self.wait_if_needed()
        
        self.requests.append(now)

# Usage
limiter = RateLimiter(max_requests=5, time_window=60)

questions = [f"Question {i}" for i in range(10)]

for question in questions:
    limiter.wait_if_needed()
    response = Completion.create(
        provider=Provider.Theb,
        prompt=question
    )
    print(f"{question}: {response[:50]}...")
```

### Streaming with Progress Indicator

Show progress while streaming responses.

```python
from gpt4free import theb
import sys

def stream_with_progress(prompt):
    """Stream response with progress indicator"""
    chars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏']
    i = 0
    
    print(f"Question: {prompt}")
    print("Response: ", end='', flush=True)
    
    response_started = False
    for chunk in theb.Completion.create(prompt=prompt):
        if not response_started:
            # Clear progress indicator
            sys.stdout.write('\r' + ' ' * 50 + '\r')
            print("Response: ", end='', flush=True)
            response_started = True
        
        print(chunk, end='', flush=True)
        i = (i + 1) % len(chars)
    
    print()  # New line

# Usage
stream_with_progress("Explain the concept of recursion in programming")
```

---

## Real-World Applications

### Chatbot Application

```python
from gpt4free import Completion, Provider

class SimpleChatbot:
    def __init__(self, provider=Provider.Theb):
        self.provider = provider
        self.history = []
    
    def chat(self, user_message):
        """Send a message and get response"""
        # Build context from history
        context = "\n".join([
            f"User: {h['user']}\nAssistant: {h['assistant']}"
            for h in self.history[-3:]  # Last 3 exchanges
        ])
        
        # Create prompt with context
        if context:
            prompt = f"{context}\nUser: {user_message}\nAssistant:"
        else:
            prompt = user_message
        
        # Get response
        response = Completion.create(
            provider=self.provider,
            prompt=prompt
        )
        
        # Update history
        self.history.append({
            'user': user_message,
            'assistant': response
        })
        
        return response
    
    def reset(self):
        """Reset conversation history"""
        self.history = []

# Usage
bot = SimpleChatbot()

print("Chatbot: Hello! Ask me anything. Type 'quit' to exit.")
while True:
    user_input = input("\nYou: ")
    if user_input.lower() in ['quit', 'exit']:
        break
    
    response = bot.chat(user_input)
    print(f"Bot: {response}")
```

### Code Explanation Tool

```python
from gpt4free import Completion, Provider

def explain_code(code, language="python"):
    """Explain what a code snippet does"""
    prompt = f"""Explain the following {language} code:

```{language}
{code}
```

Please provide:
1. What the code does
2. How it works
3. Any important concepts used"""
    
    response = Completion.create(
        provider=Provider.You,
        prompt=prompt
    )
    
    return response

# Usage
code_sample = '''
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
'''

explanation = explain_code(code_sample)
print(explanation)
```

### Document Summarizer

```python
from gpt4free import Completion, Provider

def summarize_text(text, max_words=100):
    """Summarize long text"""
    prompt = f"""Summarize the following text in about {max_words} words:

{text}

Summary:"""
    
    response = Completion.create(
        provider=Provider.Theb,
        prompt=prompt
    )
    
    return response

# Usage
long_text = """
Artificial intelligence (AI) is intelligence demonstrated by machines, 
as opposed to natural intelligence displayed by animals including humans. 
Leading AI textbooks define the field as the study of "intelligent agents": 
any system that perceives its environment and takes actions that maximize 
its chance of achieving its goals. Some popular accounts use the term 
"artificial intelligence" to describe machines that mimic "cognitive" 
functions that humans associate with the human mind, such as "learning" 
and "problem solving".
"""

summary = summarize_text(long_text, max_words=50)
print(f"Summary: {summary}")
```

### Language Translator

```python
from gpt4free import Completion, Provider

def translate(text, source_lang="English", target_lang="French"):
    """Translate text between languages"""
    prompt = f"""Translate the following {source_lang} text to {target_lang}:

{text}

Translation:"""
    
    response = Completion.create(
        provider=Provider.You,
        prompt=prompt
    )
    
    return response

# Usage
english_text = "Hello, how are you today?"
french = translate(english_text, "English", "French")
print(f"English: {english_text}")
print(f"French: {french}")

spanish = translate(english_text, "English", "Spanish")
print(f"Spanish: {spanish}")
```

### Question Answering System

```python
from gpt4free import you

def answer_question(question, context=None):
    """Answer questions with optional context"""
    if context:
        prompt = f"""Based on the following context, answer the question.

Context: {context}

Question: {question}

Answer:"""
    else:
        prompt = question
    
    result = you.Completion.create(
        prompt=prompt,
        include_links=True
    )
    
    return {
        'answer': result.text,
        'sources': result.links[:3] if result.links else []
    }

# Usage without context
result = answer_question("What is the capital of Japan?")
print(f"Answer: {result['answer']}")

# Usage with context
context = """
The Eiffel Tower is a wrought-iron lattice tower on the Champ de Mars 
in Paris, France. It is named after the engineer Gustave Eiffel, 
whose company designed and built the tower from 1887 to 1889.
"""
result = answer_question(
    "Who designed the Eiffel Tower?",
    context=context
)
print(f"Answer: {result['answer']}")
```

---

## Best Practices

### 1. Provider Selection

Choose the right provider for your needs:

```python
from gpt4free import Completion, Provider

def choose_provider(task_type):
    """Choose best provider based on task"""
    providers = {
        'quick': Provider.Theb,        # Fast, no auth
        'web': Provider.You,            # Internet access
        'advanced': Provider.ForeFront, # GPT-4
        'variety': Provider.Poe,        # Multiple models
    }
    return providers.get(task_type, Provider.Theb)

# Usage
provider = choose_provider('web')
response = Completion.create(
    provider=provider,
    prompt="What's new in technology today?"
)
```

### 2. Error Handling

Always implement proper error handling:

```python
from gpt4free import Completion, Provider
import logging

logging.basicConfig(level=logging.INFO)

def safe_completion(provider, prompt, fallback_response="I apologize, but I couldn't process that request."):
    """Safe completion with error handling"""
    try:
        response = Completion.create(provider=provider, prompt=prompt)
        return response
    except ConnectionError as e:
        logging.error(f"Connection error: {e}")
        return fallback_response
    except TimeoutError as e:
        logging.error(f"Timeout error: {e}")
        return fallback_response
    except Exception as e:
        logging.error(f"Unexpected error: {e}")
        return fallback_response

# Usage
response = safe_completion(Provider.Theb, "Hello")
print(response)
```

### 3. Response Validation

Validate responses before using them:

```python
from gpt4free import Completion, Provider

def validated_completion(provider, prompt, min_length=10):
    """Get completion and validate response"""
    response = Completion.create(provider=provider, prompt=prompt)
    
    # Validation checks
    if not response:
        raise ValueError("Empty response received")
    
    if len(response) < min_length:
        raise ValueError(f"Response too short: {len(response)} characters")
    
    if "error" in response.lower() or "sorry" in response.lower():
        # Additional checks for error messages
        pass
    
    return response

# Usage
try:
    response = validated_completion(Provider.Theb, "Hello")
    print(response)
except ValueError as e:
    print(f"Validation failed: {e}")
```

### 4. Resource Management

Properly manage resources like tokens:

```python
from gpt4free import forefront
import time

class TokenManager:
    def __init__(self):
        self.tokens = []
        self.current_index = 0
    
    def add_token(self, token):
        self.tokens.append({
            'value': token,
            'created': time.time(),
            'uses': 0
        })
    
    def get_token(self):
        if not self.tokens:
            # Create new token if none available
            token = forefront.Account.create()
            self.add_token(token)
        
        # Rotate through tokens
        token_info = self.tokens[self.current_index]
        self.current_index = (self.current_index + 1) % len(self.tokens)
        token_info['uses'] += 1
        
        return token_info['value']

# Usage
manager = TokenManager()
token = manager.get_token()
response = forefront.Completion.create(
    token=token,
    prompt="Hello",
    model="gpt-4"
)
```

---

## Error Handling

### Common Error Patterns

```python
from gpt4free import Completion, Provider
import requests.exceptions

def robust_query(prompt, provider=Provider.Theb):
    """Query with comprehensive error handling"""
    try:
        response = Completion.create(provider=provider, prompt=prompt)
        return {'success': True, 'data': response}
    
    except requests.exceptions.ConnectionError:
        return {'success': False, 'error': 'Connection failed', 'type': 'network'}
    
    except requests.exceptions.Timeout:
        return {'success': False, 'error': 'Request timed out', 'type': 'timeout'}
    
    except requests.exceptions.HTTPError as e:
        return {'success': False, 'error': f'HTTP error: {e}', 'type': 'http'}
    
    except ValueError as e:
        return {'success': False, 'error': f'Invalid value: {e}', 'type': 'validation'}
    
    except Exception as e:
        return {'success': False, 'error': f'Unknown error: {e}', 'type': 'unknown'}

# Usage
result = robust_query("What is AI?")
if result['success']:
    print(result['data'])
else:
    print(f"Error ({result['type']}): {result['error']}")
```

---

## See Also

- [Main API Documentation](API.md)
- [Provider-Specific Documentation](PROVIDERS.md)
- [Installation Guide](INSTALLATION.md)
- [GUI Documentation](GUI.md)
