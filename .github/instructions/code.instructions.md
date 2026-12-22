---
description: Rules and guidelines for writing Python and JavaScript/TypeScript code.
applyTo: "**/*.{py,js,jsx,mjs,cjs,ts,tsx}"
---

These rules apply to Python and JavaScript/TypeScript. The examples are written in Python; apply the same principles using the idioms of the language and the conventions of the project (`AGENTS.md`, linter and formatter settings), which win on conflicts.

## Code Style Guidelines

* **Use consistent indentation**: Always use spaces consistently throughout the codebase.
* **Use meaningful variable names**: Choose variable names that clearly describe their purpose and content.
* **Keep lines short**: Limit lines to a maximum of 80-100 characters for better readability.
* **Use consistent naming conventions**: Follow a consistent naming convention for variables, functions, classes, and constants.
* **Avoid magic numbers**: Replace magic numbers with named constants to improve code readability and maintainability.
* **Write comments and documentation**: Provide clear comments and documentation for complex logic, functions, and classes.
* **Follow SOLID principles**: Adhere to SOLID principles to ensure maintainable and scalable code design defined into `quality.instructions.md` file.
* **Refer to quality instructions**: For detailed guidelines on code quality, refer to the `quality.instructions.md` file.
* **Consistent error handling**: Ensure that errors are handled consistently throughout the codebase, using exceptions where appropriate.
* **Avoid code duplication**: Reuse existing functions and modules to prevent redundant code and improve maintainability.
* **Write tests**: Ensure that your code is covered by automated tests to catch regressions and verify correctness.
* **Design Patterns**: Apply appropriate design patterns to solve common software design problems effectively defined into `design-patterns.instructions.md` file.
* **Refer to design patterns instructions**: For detailed guidelines on design patterns, refer to the `design-patterns.instructions.md` file.
* **Type hints**: Use type hints (Python) or TypeScript types/JSDoc (JavaScript) for function arguments and return types to improve code readability and enable static type checking.
* **Spaces around operators**: Use spaces around operators for better readability, e.g., `a + b` instead of `a+b`.
* **Consistent line breaks**: Use consistent line breaks to improve code readability, especially for long expressions, if statements, loops, and function calls, as well as for multi-line data structures like lists and dictionaries.
* **Avoid trailing whitespace**: Ensure there is no trailing whitespace at the end of lines to maintain clean code.
* **Consistent quotation marks**: Use consistent quotation marks for strings, either single (`'`) or double (`"`), throughout the codebase.
* **Avoid mutable default arguments**: Do not use mutable objects like lists or dictionaries as default argument values in functions to prevent unexpected behavior.
* **Consistent indentation**: Use consistent indentation, preferably 4 spaces per level in Python and 2 spaces in JavaScript/TypeScript, to improve code readability and maintainability.
* **Avoid deep nesting**: Limit the depth of nested code blocks to enhance readability and reduce complexity.

## Code Examples

### Example 1: Function Definition

```python
def add_numbers(a: int, b: int) -> int:
    """
    Adds two numbers together.

    Args:
        a (int): The first number.
        b (int): The second number.

    Returns:
        int: The sum of the two numbers.
    """

    return a + b
```

### Example 2: Class Definition
```python
class Person:
    """
    Represents a person with a name and age.
    """

    def __init__(self, name: str, age: int) -> None:
        """
        Initializes a new instance of the Person class.

        Args:
            name (str): The name of the person.
            age (int): The age of the person.
        """

        self.name = name
        self.age = age

    def greet(self) -> None:
        """
        Prints a greeting message including the person's name.
        """

        print(f"Hello, my name is {self.name} and I am {self.age} years old.")
```

### Example 3: Using Exceptions

```python
def divide_numbers(a: int, b: int) -> float:
    """
    Divides two numbers.

    Args:
        a (int): The numerator.
        b (int): The denominator.

    Returns:
        float: The result of the division.

    Raises:
        ValueError: If the denominator is zero.
    """

    if b == 0:
        raise ValueError("Denominator cannot be zero.")

    return a / b
```

### Example 4: Using if-else Statements

```python
def check_number(num: int) -> str:
    """
    Checks if a number is positive, negative, or zero.

    Args:
        num (int): The number to check.

    Returns:
        str: A message indicating whether the number is positive, negative, or zero.
    """

    if not isinstance(num, int):
        raise TypeError("Input must be an integer.")

    if num > 0:
        return "The number is positive."
    elif num < 0:
        return "The number is negative."
    else:
        return "The number is zero."
```
