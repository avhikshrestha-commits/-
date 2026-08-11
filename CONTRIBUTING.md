# Contributing to MyLib

Thank you for your interest in contributing! Here's how you can help.

## Getting Started

1. Fork the repository
2. Clone your fork locally:
   ```bash
   git clone https://github.com/your-username/-.git
   cd -
   ```
3. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
4. Install with dev dependencies:
   ```bash
   pip install -e ".[dev]"
   ```

## Making Changes

1. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Make your changes
3. Write or update tests:
   ```bash
   pytest
   ```
4. Format your code:
   ```bash
   black .
   ```
5. Check linting:
   ```bash
   flake8 mylib tests
   mypy mylib
   ```
6. Commit your changes:
   ```bash
   git commit -am "Add your commit message"
   ```
7. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
8. Open a Pull Request

## Code Style

- Use [Black](https://github.com/psf/black) for formatting
- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) guidelines
- Add type hints where possible
- Write docstrings for all public functions and classes

## Testing

- Write tests for all new features
- Ensure all tests pass: `pytest`
- Aim for good coverage: `pytest --cov=mylib`

## Pull Request Guidelines

- Provide a clear description of the changes
- Reference any related issues
- Ensure all CI checks pass
- Keep commits clean and well-organized

## Questions?

Open an issue or start a discussion!
