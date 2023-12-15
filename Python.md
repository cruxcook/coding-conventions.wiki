# Python

### Contains

- [Variable Name](#variable-name)
- [Object Name](#object-name)
- [Class Name](#class-name)
- [Method Name](#method-name)
- [Constant Name](#constant-name)
- [Module Name](#module-name)
- [Package Name](#package-name)
- [Reference](#reference)

## Variable Name

```python
public_variable = "No _"
__private_variable = "Use a double __"
_protected_variable = "Use a single _"
```

- lowercase, underscore(\_) to separate words
- Meaningful name (Ex: "student" instead of "s")

## Object Name

```python
class MyClass:
    ...

object_name = MyClass()

```

- lowercase, underscore(\_) to separate words

## Class Name

```python
class MyClass
```

- UpperCamelCase
- MyClassError -> for exception classes

## Method Name

```python
class MyClass:
    def public_method(self):
        self.__private_variable = ...

    def __private_method(self):
        ...

obj = MyClass()
obj._MyClass__private_method()  # Calling the private method in the class by name mangling (._MyClass__...)
obj._MyClass__private_variable   # Calling the private variable in the class by name mangling (._MyClass__...)
```

- lowecase, underscore(\_) to separate words
- Starts with a verb.
- Uses a double underscore(\_\_) for private method / single underscore(\_) for protected method.
- Uses name mangling for accessing private methods/variables.

## Constant Name

```python
PI_NUMBER = 3.14
```

- UPPERCASE, underscore(\_) to separate words

## Module Name

```shell
my_file.py
```

- lowercase, underscore(\_) to separate words

## Package Name

```shell
from packagename.module_name import *
```

- A package must have `__init__.py` file
- lowercase, NO underscore(\_) to separate words

## Reference

- [Access Modifiers in Python](https://www.geeksforgeeks.org/access-modifiers-in-python-public-private-and-protected/)
- [Mangling in Python](https://dev.to/ayushbisht2001/mangling-in-python-3b0h)
