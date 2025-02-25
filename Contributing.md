# Contributing to Aurora Multi Tool 🤝

Thank you for your interest in contributing to Aurora Multi Tool! This document provides guidelines and instructions for contributing to the project.

## 📋 Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Development Setup](#development-setup)
- [Making Contributions](#making-contributions)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Documentation](#documentation)
- [Pull Request Process](#pull-request-process)

## 📜 Code of Conduct

- Be respectful and inclusive
- Use welcoming and professional language
- Accept constructive criticism gracefully
- Focus on what's best for the community
- Show empathy towards other community members

## 🔧 Development Setup

1. **Fork and Clone**
   ```bash
   git clone https://github.com/your-username/aurora-multi-tool.git
   cd aurora-multi-tool
   ```

2. **Set Up Development Environment**
   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   pip install -r requirements.txt
   pip install -r requirements-dev.txt
   ```

3. **Create Development Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

## 🛠️ Making Contributions

### Types of Contributions
- Bug fixes
- New features
- Documentation improvements
- Performance enhancements
- Test coverage improvements

### Workflow
1. Create an issue describing the change
2. Fork the repository
3. Create a feature branch
4. Make your changes
5. Test thoroughly
6. Submit a pull request

## 📐 Coding Standards

### Python Style Guide
- Follow PEP 8 guidelines
- Use meaningful variable and function names
- Add type hints to function parameters
- Include docstrings for classes and functions

```python
def process_data(input_data: str) -> Dict[str, Any]:
    """
    Process the input data and return formatted results.
    
    Args:
        input_data: Raw input string to process
        
    Returns:
        Dictionary containing processed data
    """
    # Implementation
```

### Code Organization
- Keep functions focused and small
- Group related functionality in classes
- Use appropriate design patterns
- Maintain separation of concerns

## ✅ Testing Guidelines

### Writing Tests
- Place tests in the `tests/` directory
- Name test files with `test_` prefix
- Use descriptive test names
- Cover both success and error cases

```python
def test_process_data_success():
    """Test successful data processing"""
    input_data = "test_input"
    result = process_data(input_data)
    assert result["status"] == "success"
    assert "data" in result
```

### Running Tests
```bash
python -m pytest
python -m pytest -v -s tests/test_specific_file.py
```

## 📚 Documentation

### Code Documentation
- Add docstrings to all public functions and classes
- Include usage examples in docstrings
- Update README.md when adding features
- Document configuration options

### Wiki Documentation
- Update wiki pages for new features
- Include screenshots where helpful
- Provide step-by-step guides
- Keep troubleshooting section current

## 🔄 Pull Request Process

1. **Before Submitting**
   - Update documentation
   - Add/update tests
   - Run full test suite
   - Format code with `black`
   - Check types with `mypy`

2. **Pull Request Template**
   ```markdown
   ## Description
   [Describe your changes]

   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Documentation update
   - [ ] Performance improvement

   ## Testing
   - [ ] Added new tests
   - [ ] All tests passing
   - [ ] Manual testing completed

   ## Screenshots
   [If applicable]
   ```

3. **Review Process**
   - Two approvals required
   - All comments must be resolved
   - CI checks must pass
   - Documentation updated

## 🏷️ Version Control

### Commit Messages
```bash
# Format
type(scope): description

# Example
feat(browser): add Firefox profile backup support
fix(drivers): resolve Windows 11 detection issue
docs(wiki): update installation guide
```

### Branch Naming
```bash
feature/description
bugfix/issue-number
docs/topic
```

## 📞 Getting Help

- Create an issue for questions
- Join our [Discord](https://discord.com/invite/RQ2NB2V9av) community
- Check existing wiki pages
- Review closed issues

---

Thank you for contributing to Aurora Multi Tool! 🌟