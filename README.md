
# Ashu Utils

[![PyPI version](https://img.shields.io/pypi/v/ashu-utils.svg)](https://pypi.org/project/ashu-utils/)
[![Python Version](https://img.shields.io/pypi/pyversions/ashu-utils.svg)](https://pypi.org/project/ashu-utils/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PyPI Downloads](https://img.shields.io/pypi/dm/ashu-utils.svg)](https://pypi.org/project/ashu-utils/)

A lightweight, simple, and reusable Python utility library designed to simplify everyday development tasks.

## Features

- Lightweight and easy to use
- Simple mathematical operations
- Custom greeting utilities
- Type-hinted functions
- Zero external runtime dependencies
- Cross-platform compatibility
- Supports Python 3.9 and above

## Installation

Install the latest version from PyPI:

```bash
pip install ashu-utils
```

Upgrade to the latest version:

```bash
pip install --upgrade ashu-utils
```

## Quick Start

```python
from ashu_utils import add, subtract, multiply, hello

print(add(10, 20))
# Output: 30

print(subtract(20, 10))
# Output: 10

print(multiply(5, 4))
# Output: 20

print(hello("Developer"))
# Output: Hello, Developer!
```

## API Reference

### Mathematical Utilities

| Function | Parameters | Return Type | Description |
|----------|------------|-------------|-------------|
| `add(a, b)` | `int, int` | `int` | Adds two numbers |
| `subtract(a, b)` | `int, int` | `int` | Subtracts two numbers |
| `multiply(a, b)` | `int, int` | `int` | Multiplies two numbers |

### Greeting Utilities

| Function | Parameters | Return Type | Description |
|----------|------------|-------------|-------------|
| `hello(name)` | `str` | `str` | Returns a personalized greeting |

## Project Structure

```text
ashu-utils/
├── src/
│   └── ashu_utils/
│       ├── __init__.py
│       ├── calculator.py
│       └── greetings.py
├── pyproject.toml
├── README.md
└── LICENSE
```

## Development

Clone the repository:

```bash
git clone https://github.com/as-ga/ashu-utils.git
cd ashu-utils
```

Create a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the package in editable mode:

```bash
pip install -e .
```

### Build from Source

```bash
pip install build
python -m build
```

The distribution files will be generated inside the `dist/` directory.

## Roadmap

- [x] Basic mathematical utilities
- [x] Greeting utilities
- [x] Initial PyPI release
- [ ] String manipulation utilities
- [ ] Date and time utilities
- [ ] Data validation utilities
- [ ] File handling utilities
- [ ] Unit testing and code coverage
- [ ] Automated CI/CD pipeline
- [ ] Comprehensive documentation

## Contributing

Contributions, bug reports, and feature requests are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

**Ashutosh Gaurav**

- GitHub: [@as-ga](https://github.com/as-ga)
- PyPI: [ashu-utils](https://pypi.org/project/ashu-utils/)


If you find this project useful, consider giving it a star on GitHub.

Made with Python.