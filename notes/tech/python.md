# Index

- [Intro](#intro)
  - [Running a Python file](#running-a-python-file)
  - [Input/ output](#input-output)
    - [Multiple values on one line](#multiple-values-on-one-line)
  - [Operators](#operators)
  - [Data types](#data-types)
- [Functions](#functions)
  - [range()](#range)
  - [Generators](#generators)
  - [\*args](#args)
  - [\*\*kwargs](#kwargs)
  - [Lambda](#lambda)
  - [map()](#map)
  - [reduce()](#reduce)
  - [filter()](#filter)
- [Decorators](#decorators)
  - [Custom decorators](#custom-decorators)
  - [@staticmethod](#staticmethod)
  - [@classmethod](#classmethod)
  - [@property](#property)
- [Math](#math)
- [Data Structures](#data-structures)
  - [String](#string)
  - [List / Array](#list--array)
  - [Tuple](#tuple)
  - [Dictionary](#dictionary)
  - [Sorted Dictionary](#sorted-dictionary)
  - [Set](#set)
  - [Sorted Set](#sorted-set)
  - [Queue and Deque](#queue-and-deque)
  - [Priority Queue](#priority-queue)
  - [List Comprehension](#list-comprehension)
- [OOP](#oop)
  - [Encapsulation](#encapsulation)
  - [Abstraction](#abstraction)
  - [Inheritance](#inheritance)
  - [Polymorphism](#polymorphism)
- [Exception Handling](#exception-handling)
- [File Handling](#file-handling)
- [Modules and Packages](#modules-and-packages)
  - [\_\_init\_\_.py](#__init__py)
- [GIL (Global Interpreter Lock)](#gil-global-interpreter-lock)


# Intro

Version: 3


## Running a Python file

Python runs a file top to bottom with the interpreter.

```bash
python3 main.py
```

The `if __name__ == "__main__":` guard decides whether code runs on direct execution or on import.

- Run directly: `__name__` is `"__main__"`, so the block runs.
- Imported: `__name__` is the module name, so the block is skipped.
- Keeps `main()` from running when a test or another file imports the module.

```python
# add.py
def add(a, b):
    return a + b


def main():
    print(add(3, 5))


if __name__ == "__main__":
    main()
```

- `python3 add.py` prints `8`.
- `import add` in another file prints nothing, and `add.add(3, 5)` is still usable.


## Input/ output

```python
name = input("Enter your name: ")
print("Hello", name)
```

### Multiple values on one line

`input()` always returns a `str`, so split and convert the values yourself.

```python
n = int(input())                        # "5"
a, b = map(int, input().split())        # "3 4"
arr = list(map(int, input().split()))   # "1 2 3 4"
names = input().split(",")              # "ann,bob" -> ["ann", "bob"]
```

Example `input.txt`:

```text
5
3 4
1 2 3 4
```

```bash
python main.py < input.txt
```


## Operators

`==` is Equality operator. Checks if the values of two objects are equal

`is` is  Identity operator. Checks if two variables point to the same object in memory

Logical operators- and, or, not


## Data types

Numeric: int, float, complex

Sequence: str, list, tuple, range

Mapping: dict

Boolean: bool

Set: set, frozenset

None: NoneType (its only value is `None`)


# Functions


## range()

generates a sequence of numbers.

range(start, stop, step)


## Generators

- special type of function that let you generate values one-by-one instead of creating and storing the entire result in memory
- use yield keyword
- Produces one value at a time
- Memory efficient- Does not store all values in memory

```python
def my_gen():
    yield 1
    yield 2
    yield 3

for x in my_gen():
    print(x)
```


## \*args

- arguments
- Allows a function to accept any number of positional arguments (0 or more).
- args is a tuple of all positional arguments passed.

```python
def greet(*args):
    for name in args:
        print(f"Hello, {name}!")

greet("Alice", "Bob", "Charlie")
```


## \*\*kwargs

- keyword arguments
- Allows a function to accept any number of keyword arguments (0 or more)
- kwargs is a dictionary of all keyword arguments passed

```python
def introduce(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

introduce(name="John", age=23, city="Delhi")
```

Argument passing (applies to all functions): Python passes object references by value.

- Mutating a mutable object (list, dict) inside a function is visible to the caller.
- Reassigning the parameter never affects the caller.


## Lambda

lambda arguments : expression

```python
add = lambda x, y: x + y
```


## map()

map(function, iterable)

Returns a lazy map object; convert it with `list()`, `tuple()` or `set()`

```python
def square(x):
    return x ** 2

numbers = [1, 2, 3, 4]
squared = map(square, numbers)
print(list(squared))  # Output: [1, 4, 9, 16]
```

```python
numbers1 = [1, 2, 3]
numbers2 = [4, 5, 6]
result = map(lambda x, y: x + y, numbers1, numbers2)
print(list(result))  # Output: [5, 7, 9]
```


## reduce()

applies a function cumulatively to an iterable, reducing it to a single value

```python
reduce(function, iterable[, initializer])
```

```python
from functools import reduce

def add(x, y):
    return x + y

a = [1, 2, 3, 4, 5]
res = reduce(add, a)
print(res)
```


## filter()

extract elements from an iterable (like a list, tuple or set) that satisfy a given condition

filter(function, iterable)

```python
def starts_a(w):
    return w.startswith("a")

li = ["apple", "banana", "avocado", "cherry", "apricot"]
res = filter(starts_a, li)
print(list(res))
```


# Decorators

a function that takes another function as an argument and returns a new function with enhanced functionality

```python
def log(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper


@log
def add(a, b):
    return a + b


print(add(2, 3))  # Calling add, then 5
```

Typical backend use cases:

- Authentication and role checks on endpoints, e.g. `@login_required`.
- Logging and timing of function calls.
- Caching expensive results, e.g. `@lru_cache`.
- Route registration, e.g. `@app.get("/users")`.


## Custom decorators

A decorator that takes its own arguments needs one more nested function. Use `functools.wraps` to keep the original function's name and docstring.

```python
import functools


def repeat(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                func(*args, **kwargs)
        return wrapper
    return decorator


@repeat(3)
def say_hi():
    print("Hi")


say_hi()  # prints Hi 3 times
```

- Practical use: `@require_role("admin")` allows only admins to call an endpoint.
- `@a` above `@b` means `a(b(func))`: the bottom decorator is applied first.


## @staticmethod

define a method that doesn't operate on an instance of class (i.e., it doesn't use self). Static methods are usually called on the class itself, though calling them on an instance also works.

```python
class MathOperations:
    @staticmethod
    def add(x, y):
        return x + y

# Using the static method
res = MathOperations.add(5, 3)
print(res)
```


## @classmethod

It is used to define a method that operates on class itself (i.e., it uses cls). Class methods can access and modify class state that applies across all instances of class.

Cannot directly access instance attributes

```python
class Employee:
    raise_amount = 1.05
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary
        
    @classmethod
    def set_raise_amount(cls, amount):
        cls.raise_amount = amount

# Using the class method
Employee.set_raise_amount(1.10)
print(Employee.raise_amount)
```


## @property

It is used to define a method as a property, which allows you to access it like an attribute

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius

    @radius.setter
    def radius(self, value):
        if value >= 0:
            self._radius = value
        else:
            raise ValueError("Radius cannot be negative")

    @property
    def area(self):
        return 3.14159 * (self._radius ** 2)

# Using the property
c = Circle(5)
print(c.radius) 
print(c.area)    
c.radius = 10
print(c.area)
```


# Math

| Operation | Syntax |
| --- | --- |
| Absolute value | `abs(-5)` |
| Max / min | `max(3, 7)` / `min(3, 7)` |
| Sum of an iterable | `sum([1, 2, 3])` |
| Power | `2 ** 10` or `pow(2, 10)` |
| Modular power | `pow(2, 10, 1000000007)` |
| Square root | `math.sqrt(16)` |
| Integer square root (rounded down) | `math.isqrt(17)` |
| Cube root (3.11+) | `math.cbrt(27)` |
| Round up / down | `math.ceil(4.1)` / `math.floor(4.9)` |
| Round to nearest (ties go to the even number) | `round(4.5)` gives `4` |
| Division / floor division | `7 / 2` gives `3.5`<br>`7 // 2` gives `3` |
| Remainder (takes the sign of the divisor) | `-7 % 2` gives `1` |
| Quotient and remainder | `divmod(7, 2)` |
| GCD / LCM (`lcm` is 3.9+) | `math.gcd(12, 18)` / `math.lcm(4, 6)` |
| Natural log / base 10 / base 2 | `math.log(x)` / `math.log10(x)` / `math.log2(x)` |
| `e` to the power x | `math.exp(1)` |
| Infinity | `float("inf")` / `float("-inf")`<br>`math.inf` / `-math.inf` |
| Constants | `math.pi`, `math.e` |
| Random float in `[0.0, 1.0)` | `random.random()` (`import random`) |
| Random integer, both ends included | `random.randint(1, 10)` |

Python integers have arbitrary precision, so they don't overflow.


# Data Structures


## String

Immutable

| Operation | Syntax |
| --- | --- |
| Returns the length of the string | `len(s)` |
| Converts all characters to lowercase/ uppercase | `s.lower() / s.upper()` |
| Removes leading and trailing whitespaces | `s.strip()` |
| Replaces all occurrences of old with new | `s.replace(old, new)` |
| Splits string into a list by separator | `s.split(sep)` |
| Joins list of strings into a single string with separator | `sep.join(list)` |
| Returns index of first occurrence of substring, -1 if not found | `s.find(sub)` |
| Returns number of occurrences of substring | `s.count(sub)` |
| Access a substring or range (slicing) | `s[start:end:step]` |
| Access a character by index | `s[index]` |


## List / Array

| Operation | Syntax |
| --- | --- |
| Create an empty list | `l = []` or `l = list()` |
| Create a list with values | `l = [1, 2, 3]` |
| Access an element by index | `l[index]` |
| Access a sublist or range (slicing) | `l[start:end:step]` |
| Returns the number of elements | `len(l)` |
| Adds an element to the end | `l.append(element)` |
| Inserts an element at a specific index | `l.insert(index, element)` |
| Removes the first occurrence of a value | `l.remove(value)` |
| Removes and returns element at index | `l.pop(index)` |
| Deletes element(s) by index or slice | `del l[index] / del l[start:end]` |
| Sorts the list | `l.sort() / l.sort(reverse=True)` |
| Returns a sorted copy without modifying original | `sorted(l)` |
| Reverses the elements in place | `l.reverse()` |
| Returns a reversed iterator | `reversed(l)` |
| Creates a shallow copy of the list | `l.copy()` |
| Extends list by appending elements from iterable | `l.extend(iterable)` |
| Removes all elements | `l.clear()` |

2D list/ matrix

| Operation | Syntax |
| --- | --- |
| Create an empty 2D list | `l = []` or `l = list()` |
| Create a 2D list with values | `l = [[1, 2, 3], [4, 5, 6]]` |
| Access element at row i, column j | `l[i][j]` |
| Number of rows | `len(l)` |
| Number of columns in row i | `len(l[i])` |


## Tuple

immutable ordered collection of elements

| Operation | Syntax |
| --- | --- |
| Create a tuple | `t = (1, 2, 3)` |
| Create a single-element tuple | `t = (1,)` |
| Access element by index | `t[index]` |
| Access a range (slicing) | `t[start:end:step]` |
| Length of tuple | `len(t)` |
| Check membership | `value in t` |
| Concatenate tuples | `t1 + t2` |
| Convert list to tuple | `tuple(l)` |
| Convert tuple to list | `list(t)` |
| Unpack tuple elements | `a, b, c = t` |


## Dictionary

- stores the value in key: value pairs
- Values in a dictionary can be of any data type and can be duplicated, whereas keys can't be repeated and must be hashable (e.g. `str`, `int`, a tuple of hashable values)
- Internally uses hashing

| Operation | Syntax |
| --- | --- |
| Create a dictionary | `d = {"a": 1, "b": 2}` |
| Create an empty dictionary | `d = {}` or `d = dict()` |
| Access value by key | `d["a"]` |
| Safely get a value from a dictionary without throwing an error | `d.get("a", None)` |
| Check if key exists | `"a" in d` |
| Add or update key-value pair | `d["c"] = 3` |
| Remove key-value pair | `del d["a"]` |
| Iterate over keys | `for key in d:`<br>`    print(key)` |
| Iterate over values | `for value in d.values():`<br>`    print(value)` |
| Iterate over key-value pairs | `for key, value in d.items():`<br>`    print(f"{key}: {value}")` |
| Remove and return value for a key | `d.pop("a")` |
| Remove and return last inserted item | `d.popitem()` |
| Clear all items | `d.clear()` |


## Sorted Dictionary

| Operation | Syntax |
| --- | --- |
| Import | `from sortedcontainers import SortedDict` |
| Create | `sd = SortedDict()` |
| Add or update | `sd[key] = value` |
| Get value | `sd.get(key)` |
| Remove key | `del sd[key]` or `sd.pop(key)` |
| Check if key exists | `key in sd` |
| Smallest / largest entry | `sd.peekitem(0)` / `sd.peekitem(-1)` |
| Remove and return smallest / largest entry | `sd.popitem(0)` / `sd.popitem()` |
| Key at index `i` | `sd.peekitem(i)[0]` |
| Index of first key `>= k` (ceiling) | `sd.bisect_left(k)` |
| Index of first key `> k` (higher) | `sd.bisect_right(k)` |
| Index of last key `<= k` (floor) | `sd.bisect_right(k) - 1` |
| Index of last key `< k` (lower) | `sd.bisect_left(k) - 1` |
| Iterate in key order | `for key, value in sd.items():` |
| Size | `len(sd)` |


## Set

- unordered collection
- do not contain duplicates
- Implemented using hash tables internally

| Operation | Syntax |
| --- | --- |
| Create a set | `s = {1, 2, 3}` |
| Create an empty set (`{}` creates a dict, not a set) | `s = set()` |
| Create a set from an iterable (duplicates removed) | `s = set([1, 2, 2, 3])` |
| Number of elements | `len(s)` |
| Check membership | `2 in s` |
| Add an element | `s.add(4)` |
| Add multiple elements from an iterable | `s.update([4, 5])` |
| Remove an element (error if not found) | `s.remove(2)` |
| Remove an element (no error if not found) | `s.discard(2)` |
| Remove and return an arbitrary element | `s.pop()` |
| Clear all elements | `s.clear()` |
| Creates a shallow copy | `s.copy()` |


## Sorted Set

Python has no built-in sorted set. Use `SortedSet` from the third-party `sortedcontainers` package (`pip install sortedcontainers`).

| Operation | Syntax |
| --- | --- |
| Import | `from sortedcontainers import SortedSet` |
| Create | `ss = SortedSet()` or `ss = SortedSet([3, 1, 2])` |
| Add element | `ss.add(x)` |
| Remove element (no error if not found) | `ss.discard(x)` |
| Check membership | `x in ss` |
| Smallest / largest | `ss[0]` / `ss[-1]` |
| Remove and return smallest / largest | `ss.pop(0)` / `ss.pop()` |
| Index of first element `>= x` (ceiling) | `ss.bisect_left(x)` |
| Index of first element `> x` (higher) | `ss.bisect_right(x)` |
| Index of last element `<= x` (floor) | `ss.bisect_right(x) - 1` |
| Index of last element `< x` (lower) | `ss.bisect_left(x) - 1` |
| Iterate over a value range (inclusive) | `for v in ss.irange(low, high):` |
| Size | `len(ss)` |


## Queue and Deque

| Operation | Syntax |
| --- | --- |
| Import | `from collections import deque` |
| Create | `q = deque()` or `q = deque([1, 2, 3])` |
| Enqueue (add at end) | `q.append(x)` |
| Dequeue (remove from front) | `q.popleft()` |
| Add at front | `q.appendleft(x)` |
| Remove from end | `q.pop()` |
| Peek front / end | `q[0]` / `q[-1]` |
| Check if empty | `not q` |
| Size | `len(q)` |
| Clear | `q.clear()` |


## Priority Queue

Use `heapq`, which keeps a normal `list` as a binary min-heap. Push and pop are O(log n), peek is O(1).

| Operation | Syntax |
| --- | --- |
| Import | `import heapq` |
| Create an empty heap | `h = []` |
| Convert a list into a heap, O(n) | `heapq.heapify(h)` |
| Add element | `heapq.heappush(h, x)` |
| Remove and return min | `heapq.heappop(h)` |
| Peek min | `h[0]` |
| Push, then pop min | `heapq.heappushpop(h, x)` |
| Pop min, then push | `heapq.heapreplace(h, x)` |
| Max-heap (any version): negate values | `heapq.heappush(h, -x)`<br>`-heapq.heappop(h)` |
| Max-heap (3.14+) | `heapq.heapify_max(h)`<br>`heapq.heappush_max(h, x)`<br>`heapq.heappop_max(h)` |
| `k` largest / smallest | `heapq.nlargest(k, l)` / `heapq.nsmallest(k, l)` |
| Size | `len(h)` |


## List Comprehension

```python
[expression for item in iterable if condition]
```

- expression → the value to store in the list
- item → variable representing each element in the iterable
- iterable → a sequence (like list, range, string, etc.)
- condition (optional) → filters which elements are included

```python
a = [1, 2, 3, 4, 5]
res = [val * 2 for val in a if val % 2 == 0]
print(res)
```


# OOP

```python
class User:
    def __init__(self):
        self.name = "John"
        self.age = 22

u = User()

# --- hasattr ---
print(hasattr(u, "name"))   # True
print(hasattr(u, "city"))   # False

# --- getattr ---
print(getattr(u, "name"))           # John
print(getattr(u, "city", "Unknown"))  # Unknown (default)

# --- setattr ---
setattr(u, "city", "Delhi")   # create new attribute
setattr(u, "age", 23)         # update existing attribute

print(u.city)  # Delhi
print(u.age)   # 23
```

```python
# Define a class
class Car:
    def __init__(self, brand, model):
        self.brand = brand       # attribute
        self.model = model       # attribute

    def drive(self):             # method
        print(f"{self.brand} {self.model} is driving")

# Create objects (instances) of the class
car1 = Car("Toyota", "Corolla")
car2 = Car("Honda", "Civic")

# Access attributes
print(car1.brand)   # Output: Toyota
print(car2.model)   # Output: Civic

# Call methods
car1.drive()        # Output: Toyota Corolla is driving
car2.drive()        # Output: Honda Civic is driving
```


## Encapsulation

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance  # "private" by name mangling

    def deposit(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance

acc = BankAccount(1000)
acc.deposit(500)
print(acc.get_balance())  # Output: 1500
# print(acc.__balance)    ❌ AttributeError (stored as acc._BankAccount__balance)
```


## Abstraction

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Rectangle(Shape):
    def __init__(self, w, h):
        self.width = w
        self.height = h

    def area(self):
        return self.width * self.height

r = Rectangle(5, 4)
print(r.area())  # Output: 20
```


## Inheritance

```python
class Vehicle:
    def __init__(self, brand):
        self.brand = brand
    
    def start(self):
        print(f"{self.brand} is starting")

class Car(Vehicle):  # Car inherits from Vehicle
    def __init__(self, brand):
        super().__init__(brand)  # Call parent constructor
    
    def drive(self):
        print(f"{self.brand} is driving")

c = Car("Toyota")
c.start()  # Output: Toyota is starting (inherited)
c.drive()  # Output: Toyota is driving
```


## Polymorphism

```python
class Bird:
    def speak(self):
        print("Some generic sound")

class Parrot(Bird):
    def speak(self):
        print("Squawk!")

class Crow(Bird):
    def speak(self):
        print("Caw!")

b1 = Parrot()
b2 = Crow()

b1.speak()  # Output: Squawk!
b2.speak()  # Output: Caw!
```


# Exception Handling

```python
try:
      # Code 
except SomeException:
      # Code 
else:
     # Code 
finally:
    # Code
```

```python
raise Exception("Error message")
```


# File Handling

```python
# 1. Create and write to a file
file_name = "example.txt"
with open(file_name, "w") as f:  # 'w' mode creates the file
    f.write("Hello, this is the first line.\n")
    f.write("This is the second line.\n")

print("File created and written successfully!")

# 2. Read the entire file
with open(file_name, "r") as f:  # 'r' mode for reading
    content = f.read()
print("\nRead entire file:")
print(content)

# 3. Read file line by line
print("Read file line by line:")
with open(file_name, "r") as f:
    for line in f:
        print(line.strip())

# 4. Append to the file
with open(file_name, "a") as f:  # 'a' mode for append
    f.write("This line is appended.\n")
print("\nLine appended successfully!")
```


# Modules and Packages

A module is a single `.py` file; a package is a folder of modules that can be imported together.


## \_\_init\_\_.py

`__init__.py` makes a folder a package.

- Runs once on first import.
- Can re-export names to shorten imports.

```python
# shapes/__init__.py
from .circle import Circle

# usage: from shapes import Circle
```

If missing (Python 3.3+):

- Imports still work (namespace package).
- Re-exports and init code are lost.
- Some tools skip the folder, e.g. `setuptools.find_packages()`.
- Add an empty one to be safe.


# GIL (Global Interpreter Lock)

The GIL is a lock that lets only one thread run Python code at a time, even on a multi-core CPU.

Why we need it

- Python's memory management (reference counting) is not thread-safe, so the GIL stops two threads from corrupting an object's count at the same time
- It keeps single-threaded code fast and makes C extensions simpler to write

How to get real multi-threading (parallelism)

- Use `multiprocessing`: each process has its own interpreter and its own GIL
- Use the free-threaded build (no GIL)
- Use libraries that release the GIL in their C code (e.g. NumPy)
- For I/O-bound work, normal threads or `asyncio` are enough, since the GIL is released while waiting
