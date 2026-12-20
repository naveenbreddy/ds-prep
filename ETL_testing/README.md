# Python Test Automation & Validation with pytest

This repository demonstrates automated data validation and unit testing strategies in Python using `pytest` and `ipytest`. It covers test parametrization, fixtures, shared decorators, and class-based test grouping for validating tabular datasets (Pandas DataFrames).

## 🚀 Key Features Covered
- **Unit Testing**: Standard tests with assertions for utility functions (e.g., primality tests).
- **Parameterized Tests**: Eliminating redundant tests using `@pytest.mark.parametrize` to run tests over multiple datasets.
- **Advanced Fixtures**: Chaining fixtures and passing test fixtures as parameterized arguments using `request.getfixturevalue`.
- **Test Organization**: Grouping test suites into clean classes using shared decorator variables to avoid repetition.
- **Data Validation Suite**: Real-world DataFrame checks targeting null values, duplicate records, and key consistency between source and target sets.

## 📁 Project Structure
- `Setup & Configurations`: Installation and autoconfig of `ipytest` with color outputs.
- `Unit Testing & Parametrization`: Basic assertion patterns and parameterization.
- `pytest Fixtures`: Exploring local state injection and relational fixtures.
- `Advanced Comparisons`: Techniques to compare multiple datasets cleanly (Class-based vs Variable Decorators).
- `Data Integrity Checks`: Assertions verifying constraints such as missing values, uniqueness, and reference integrity.

## 🛠️ Getting Started

### Prerequisites
Make sure you have the required dependencies installed:
```bash
pip install pytest pandas ipytest
```

### Running the Tests
Within a Jupyter Notebook, you can run the test suite inline with:
```python
import ipytest
ipytest.run("-vv")
```

Or execute pytest directly from your terminal:
```bash
pytest -v
```
