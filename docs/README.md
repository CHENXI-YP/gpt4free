# GPT4Free Documentation

Welcome to the comprehensive documentation for the gpt4free project. This documentation provides detailed information about the API, providers, installation, and usage patterns.

## 📚 Documentation Index

### 🚀 Getting Started

- **[Installation Guide](INSTALLATION.md)** - Complete installation instructions for all platforms
  - Standard installation with pip
  - Poetry installation
  - Docker installation
  - Platform-specific instructions
  - Troubleshooting

### 📖 API Documentation

- **[Main API Documentation](API.md)** - Core API reference
  - Provider enum
  - Completion class
  - Response models
  - Common parameters
  - Error handling
  - Rate limiting

- **[Provider-Specific Documentation](PROVIDERS.md)** - Detailed provider guides
  - Theb Provider (GPT-3.5, streaming)
  - You Provider (GPT-3.5 with internet access)
  - ForeFront Provider (GPT-4)
  - Quora/Poe Provider (GPT-4, Claude+)
  - UseLess Provider (GPT-3.5-turbo)
  - CoCalc Provider (GPT-based chatbot)
  - Comparison table

### 💡 Examples and Tutorials

- **[Examples and Usage Patterns](EXAMPLES.md)** - Practical examples
  - Basic usage
  - Provider-specific examples
  - Advanced patterns
  - Real-world applications
  - Best practices
  - Error handling

### 🖥️ User Interface

- **[GUI Documentation](GUI.md)** - User interface guides
  - Streamlit GUI
  - Query methods module
  - PyWebIO GUI
  - Customization
  - Advanced features

## 🎯 Quick Start

### Installation

```bash
# Clone repository
git clone https://github.com/xtekky/gpt4free.git
cd gpt4free

# Install dependencies
pip3 install -r requirements.txt
```

### Basic Usage

```python
from gpt4free import Completion, Provider

# Simple completion
response = Completion.create(
    provider=Provider.Theb,
    prompt="What is artificial intelligence?"
)
print(response)
```

### Launch GUI

```bash
cp gui/streamlit_app.py .
streamlit run streamlit_app.py
```

## 📋 Provider Comparison

| Provider | GPT-4 | GPT-3.5 | Streaming | Auth Required | Internet Access |
|----------|-------|---------|-----------|---------------|-----------------|
| Theb | ❌ | ✅ | ✅ | ❌ | ❌ |
| You | ❌ | ✅ | ❌ | ❌ | ✅ |
| ForeFront | ✅ | ✅ | ✅ | ✅ (auto) | ❌ |
| Poe | ✅ | ✅ | ✅ | ✅ (auto) | ❌ |
| UseLess | ❌ | ✅ | ❌ | ❌ | ❌ |
| CoCalc | ❌ | ✅ | ❌ | ✅ (manual) | ❌ |

## 🔍 Documentation Features

### Comprehensive Coverage

- **Complete API Reference**: All classes, methods, and parameters documented
- **Provider Details**: In-depth documentation for each provider
- **Code Examples**: Hundreds of working code examples
- **Best Practices**: Industry-standard patterns and recommendations
- **Troubleshooting**: Solutions to common issues

### Easy Navigation

- **Table of Contents**: Every document has a detailed TOC
- **Cross-References**: Links between related documentation
- **Search-Friendly**: Organized structure for easy searching
- **Code Highlighting**: Syntax-highlighted code blocks

### Practical Focus

- **Real-World Examples**: Applications you can use immediately
- **Copy-Paste Ready**: All examples are tested and ready to use
- **Progressive Learning**: From basic to advanced usage
- **Common Patterns**: Solutions to typical use cases

## 📚 Learning Path

### For Beginners

1. Start with [Installation Guide](INSTALLATION.md)
2. Read [Basic Usage](EXAMPLES.md#basic-usage) in Examples
3. Try the [GUI](GUI.md) for visual interaction
4. Explore [Simple Examples](EXAMPLES.md#provider-specific-examples)

### For Developers

1. Review [Main API Documentation](API.md)
2. Study [Provider-Specific Documentation](PROVIDERS.md)
3. Implement [Advanced Patterns](EXAMPLES.md#advanced-patterns)
4. Build [Real-World Applications](EXAMPLES.md#real-world-applications)

### For Advanced Users

1. Deep dive into [Provider Documentation](PROVIDERS.md)
2. Implement [Custom Solutions](EXAMPLES.md#advanced-patterns)
3. Optimize with [Best Practices](EXAMPLES.md#best-practices)
4. Contribute improvements back to the project

## 🎓 Use Cases

### Content Generation

```python
from gpt4free import Completion, Provider

response = Completion.create(
    provider=Provider.ForeFront,
    prompt="Write a blog post about machine learning"
)
```

### Code Assistance

```python
from gpt4free import you

result = you.Completion.create(
    prompt="How do I implement a binary search in Python?"
)
print(result.text)
```

### Research & Information

```python
from gpt4free import you

result = you.Completion.create(
    prompt="Latest developments in quantum computing",
    include_links=True
)
print(f"Answer: {result.text}")
print(f"Sources: {result.links[:3]}")
```

### Conversational AI

```python
from gpt4free import quora

token = quora.Account.create()
response = quora.Completion.create(
    model='GPT-4',
    prompt='Tell me a story about a space explorer',
    token=token
)
print(response.text)
```

## 🛠️ Development

### Project Structure

```
gpt4free/
├── gpt4free/           # Main package
│   ├── __init__.py     # Main API
│   ├── theb/           # Theb provider
│   ├── you/            # You provider
│   ├── forefront/      # ForeFront provider
│   ├── quora/          # Poe/Quora provider
│   ├── usesless/       # UseLess provider
│   └── cocalc/         # CoCalc provider
├── gui/                # GUI components
├── docs/               # Documentation (you are here)
├── testing/            # Test files
└── unfinished/         # Work in progress
```

### Contributing to Documentation

To contribute or improve documentation:

1. Follow the existing structure and style
2. Include code examples for all features
3. Test all code examples before submitting
4. Add cross-references to related sections
5. Update the table of contents

## 🔗 External Resources

- **GitHub Repository**: https://github.com/xtekky/gpt4free
- **Discord Community**: https://discord.gg/gpt4free
- **Issue Tracker**: https://github.com/xtekky/gpt4free/issues

## 📝 Documentation Updates

This documentation is actively maintained. Last updated: 2025-10-04

### Recent Changes

- ✅ Complete API documentation
- ✅ Provider-specific guides
- ✅ Comprehensive examples
- ✅ Installation instructions
- ✅ GUI documentation

## ⚖️ Legal Notice

This repository is intended for **educational purposes only**. Please review the main [README](../README.md) for important legal information and disclaimers.

## 🆘 Getting Help

If you need help:

1. **Check Documentation**: Search these docs first
2. **Review Examples**: Look for similar use cases in [Examples](EXAMPLES.md)
3. **Search Issues**: Check [GitHub Issues](https://github.com/xtekky/gpt4free/issues)
4. **Ask Community**: Join [Discord](https://discord.gg/gpt4free)
5. **Create Issue**: If you found a bug or need a feature

## 📄 License

This project is licensed under the GNU GPL v3. See the [LICENSE](../LICENSE) file for details.

---

**Happy Coding!** 🚀

For questions or feedback about the documentation, please open an issue on GitHub.
