---
description: Provides a set of techniques to prevent potential code problems, aiming to produce resilient code that responds properly to unexpected situations and is easy to understand and maintain.
applyTo: "**/*.{py,js,jsx,mjs,cjs,ts,tsx}"
---

## Programming techniques

Defensive programming is the recognition that programs will have problems and will be modified.

|Technique|Description|
|-------|---------|
|**Style and Design**|Comments (lines, paragraphs, functions and control structures) and meaningful names for variables, methods and classes|
|**Prioritize clarity over conciseness**|Make the code read like a book and always prioritize simplicity|
|**Don't let others touch what they shouldn't**|Make extensive use of encapsulation (private and public members, etc.)|
|**Check all return values**|Tests must check every possible return value; use a small sample that covers practically every case|
|**Manage resources**|Whenever you open a file, a connection, etc., close it|
|**Initialize all variables when declaring them**|Every variable must be initialized|
|**Declare variables as late as possible**|Always declare them as close as possible to where they are used|
|**Always use the language's standard features**|Don't reinvent the wheel unless it is necessary|
|**Use a logging system**|Log generously|
|**Follow the language idiom**|Always code in English|
|**Check numeric limits**|Write defensive code that does not break at a given numeric limit|
|**Use constants**|Get rid of magic numbers|
|**Decompose into atomic functions**|Always keep functions as small as possible, doing only what they are meant to do|
|**Use function paragraphs**|Split the body of a function into paragraphs|
|**Use typing**|If the language is dynamically typed, find a way to make callers use only the expected type through type hints, TypeScript and defensive code, e.g. exceptions|
|**Headers and docstrings**|Document your code (docstrings in Python, JSDoc in JavaScript/TypeScript)|
|**Appropriate error handling**|Handle errors at the appropriate level using exceptions|
|**Assertions**|Use them in parts of the code where an error cannot be tolerated and the application must stop if it happens|
|**Assume the worst**|Always assume the worst can happen in your code and prepare it to withstand those events|

## Comments and Docstrings

Always make it a priority to keep comments up to date with code changes, and always comment in English!
* **Commenting a single line**:
  - When the line of code is extremely complicated and cannot be simplified
  - When recording an error that has already happened on that line
* **Commenting a code paragraph**:
  - At most two lines, explaining *why* instead of *how*,
  - Use the comment to prepare the reader for what comes next,
  - If it is done for performance reasons, make the benefit clear
* **Commenting variable declarations**:
  - Describe aspects of the variable that its name cannot express,
  - For example, the unit of measure, the allowed range of numeric values, or the documentation of global variables
  - They must be separated from the variable by at least two spaces.
* **Commenting control structures**:
  - For decision structures such as `if` and `match`, you can comment the reason for the decision and a summary of the result,
  - For loops, you can state their purpose; always place the comment before the control structure
* **Docstrings** (JSDoc in JavaScript/TypeScript):
  - Write docstrings for every public module, function, class and method.
  - They are not required for "private" methods, but it is recommended to have a comment explaining what the method does.
  - This comment must come right after the private method declaration.

## SOLID
* **High cohesion**: A design quality factor meaning that each class has its own well-defined responsibility.
* **Low coupling**: A design quality factor that measures the interdependence between modules; loosely coupled modules are more independent.
* **Single responsibility principle**: Each class/method must have a single responsibility. An `Account` class is not responsible for making transfers; it must delegate that responsibility to a transfer class, making the classes more cohesive.
* **Open-closed principle**: A class should be open for extension (inheritance) and closed for modification, that is, your class must be extensible. For example, create a `Car` class and several other classes that inherit from `Car` to extend it, such as `SedanCar`, `EconomyCar`, `BrokenCar`, `UglyCar`, etc., each one responsible for its own changes.
* **Liskov substitution principle**: The client should use the service of the abstract (general) class without knowing that it is using a specific concrete service. For example, given the abstract `Car` class and the concrete `Gol` and `Palio` classes that inherit from it, the client can use a `Car` without knowing whether it is a `Gol` or a `Palio`. It is more common in statically typed languages, which is not the case of Python.
* **Interface segregation principle**: An interface must not force its implementers to implement methods that add no value to them. For example, the `Mammal` class has the `walk` and `speak` methods to be implemented by `Person` and `Dog`, which are mammals; but a dog does not speak, so it must not be forced to implement that method — it should create its own `bark` method.
* **Dependency inversion principle**: A class should depend on abstract classes/interfaces and not on the concrete classes that hold the implementation. It is similar to Liskov substitution, but focused on dependencies: a car factory should depend on the abstract `Car` class and not on the concrete `Gol` or `Palio` classes.
