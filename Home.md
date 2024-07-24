# Welcome to the rio wiki!

We recently launched Rio, our new framework designed to help you create web and local applications using just pure Python. The response from our community has been overwhelmingly positive and incredibly motivating for our team.

With the praise has come a wave of curiosity. The most common question we've encountered is, **"How does Rio actually work?"** If you've been wondering the same thing, you're in the right place! Here we'll explore the inner workings of Rio and uncover what makes it so powerful.

- What are Components?
- How does observing Attributes work?
- How does Diffing and Reconciliation work?

We are currently working on technical description for:
- How does the Client-Server Communication work?
- How does our Layouting work?

## Components are Dataclasses

Among the numerous classes and functions in Rio, one stands out as indispensable: `rio.Component`. This base class is omnipresent throughout the code, forming the foundation for every component in an app, including both user-defined and built-in components.

Components in Rio have several key responsibilities. Primarily, they manage the state of your app. For instance, when a user enters text into a `rio.TextInput`, you'll need to store that value. Simply asking for user input without saving it won't make for a satisfying user experience. ;)

To streamline value storage, all Rio components are designed to automatically function as `dataclass`es. Dataclasses in Python help reduce boilerplate code for many simple classes. For example, if you need to store information about a customer, without using dataclasses, your code might look like this:

```python
class Cat:
    def __init__(self, name: str, age: int, loves_catnip: bool) -> None:
        self.name = name
        self.age = age
        self.loves_catnip = loves_catnip
```

This approach is functional but quite verbose. Notice how each attribute name must be repeated three times: once as the function parameter, once as the class attribute, and once to assign the parameter value to the attribute. The redundancy becomes even more cumbersome when inheritance is introduced:

```py
class Animal:
    def __init__(self, name: str, age: int) -> None:
        self.name = name
        self.age = age


class Cat(Animal):
    def __init__(self, name: str, age: int, loves_catnip: bool) -> None:
        super().__init__(name, age)
        self.loves_catnip = loves_catnip


class Dog(Animal):
    def __init__(self, name: str, age: int, is_good_boy: bool) -> None:
        super().__init__(name, age)
        self.is_good_boy = is_good_boy
```

Notice how often we had to write same the attribute names. This repetition is so common that the developers of Python introduced dataclasses as a simpler alternative. 

Here's how the same scenario looks using dataclasses:

```python
from dataclasses import dataclass


@dataclass
class Animal:
    name: str
    age: int


@dataclass
class Cat(Animal):
    loves_catnip: bool


@dataclass
class Dog(Animal):
    is_good_boy: bool
```

This approach is much simpler and requires significantly less effort while achieving the same result. Additionally, dataclasses offer extra benefits, such as an automatic comparison function (amongst others), allowing us to easily check if two instances are identical.

Since Rio components need to store values **and** all inherit from `rio.Component`, it made perfect sense to make them all dataclasses. This is why Rio components always come with the same, familiar structure:

```python
class CatInput(rio.Component):
    name: str
    age: int
    loves_catnip: bool

    def build(self) -> rio.Component:
        return ...
```

This structure should look familiar: attributes are defined at the top, there's no `__init__` function, and a `build` method is used to create the component's user interface. Whenever any of the attributes change, build is called again, updating the component accordingly.

This raises the question: how does Rio detect when a component changes?