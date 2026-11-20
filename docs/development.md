# 🛠️ Development Guide

The code needs to run on Linux but can be developed anywhere with Python version >= 3.11

```bash
# Clone repository
git clone --recurse-submodules https://github.com/VoltCyclone/PCILeechFWGenerator
cd PCILeechFWGenerator

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install development dependencies
pip install -e ".[dev]"

# Install pre-commit hooks
pre-commit install

# Run tests
pytest tests/
```

## 📦 Building from Source

```bash
# Build distributions
python -m build

# Install locally (the wheel bundles the board files)
pip install dist/*.whl
```

## Unit testing

TUI Tests are next to the code in the tui dir, app tests are in the tests/ dir.
`make test` in the repo is the easiest way to run unit tests locally. CI also runs Bandit and pip-audit. The github action will run them in CI.

## 🤝 Contributing

We welcome contributions! Please see [`CONTRIBUTING.md`](https://github.com/VoltCyclone/PCILeechFWGenerator/blob/main/CONTRIBUTING.md) for detailed guidelines.

**Quick Start:**
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes with tests
4. Submit a pull request

## 🏗️ Architecture

The project is structured as follows:

- **Core Generator**: Main PCILeech firmware generation logic
- **TUI Interface**: Modern terminal interface using Textual
- **VFIO Integration**: Linux VFIO driver interaction
- **Template System**: SystemVerilog template processing
- **Testing Framework**: Comprehensive test suite

## 📝 Coding Standards

- Follow PEP 8 style guidelines
- Use type hints for all functions
- Write comprehensive docstrings
- Add unit tests for new features
- Use descriptive commit messages

## 🔍 Debugging

The project includes extensive logging and debugging features:

```bash
# Verbose logging (global flag goes before the subcommand)
sudo -E python3 pcileech.py --verbose build --bdf 0000:03:00.0 --board pcileech_35t325_x1

# Use interactive debugger
sudo -E python3 -m pdb pcileech.py build --bdf 0000:03:00.0 --board pcileech_35t325_x1
```

## 🐳 Container Development

```bash
# Build development container
podman build -t pcileech-dev .

# Run with development mounts
podman run -it --privileged \
  -v $(pwd):/workspace \
  pcileech-dev bash
```
