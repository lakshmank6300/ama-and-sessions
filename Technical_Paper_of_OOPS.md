# Object Oriented Programming in Python

## Introduction to Class and Object

In programming, a **class** is a blueprint and an **object** is a real instance created from that blueprint.

Real-world example:

If advanced AI wants to create artificial humans, it will not manually create every human one by one.
Instead, it creates a **Human class** once and then generates thousands of human objects automatically.

* **Class** → Blueprint of a human
* **Objects** → Individual humans
* **Attributes** → Name, age, etc.
* **Methods** → Actions like eat(), sleep()

---

## Example Code

```python
class Human:

    def __init__(self, name):
        self.name = name

    def eat(self):
        #fill the stomach
        #take the food to mouth with hand
        #chew the food
        pass

    def sleep(self):
        #stop thinking
        #start dreams
        pass


# Creating Humans
John = Human("John")
Alice = Human("Alice")

John.eat()
Alice.sleep()
```

### Output

```python
John is eating
Alice is sleeping
```

---

## Where Do We Use Classes and Objects?

Classes and objects are used when we want to model real-world entities.

Examples:

* Banking systems → Customer objects
* Hospital systems → Patient objects
* Game development → Player objects
* AI systems → Human/Robot objects
* E-commerce → Product objects

Without classes, managing large applications becomes messy and repetitive.

---

# Four Principles of OOPS

1. Inheritance
2. Abstraction
3. Polymorphism
4. Encapsulation

---

# 1. Inheritance

## Definition

Inheritance is the process where one class acquires properties and methods from another class.

* Parent Class → Base class
* Child Class → Derived class

This helps in **code reusability**.

---

## Example Code

```python
class Human:

    def speak(self):
        print("Human can speak")


class Student(Human):

    def study(self):
        print("Student can study")


s = Student()

s.speak()
s.study()
```

---

# Types of Inheritance

1. Single Inheritance
2. Multiple Inheritance
3. Multilevel Inheritance
4. Hierarchical Inheritance
5. Hybrid Inheritance



## 1. Single Inheritance

One child inherits from one parent.

```text
A
|
B
```

```python


class Animal:                    
    def eat(self):                         
        print("Animal is eating")
                                 
class Dog(Animal):
    def bark(self):
        print("Dog is barking")


dog = Dog()

dog.eat()
dog.bark()

```

---

## 2. Multiple Inheritance

One child inherits from multiple parents.

```text
A   B
 \ /
  C
```

```python

class Camera:

    def click_photo(self):
        print("Photo clicked")


class MusicPlayer:

    def play_music(self):
        print("Playing music")


class Smartphone(Camera, MusicPlayer):

    def call(self):
        print("Calling...")


phone = Smartphone()

phone.click_photo()
phone.play_music()
phone.call()


```

---

## 3. Multilevel Inheritance

Inheritance happens in levels.

```text
A
|
B
|
C
```

```python
class Vehicle:

    def start(self):
        print("Vehicle started")


class Car(Vehicle):

    def drive(self):
        print("Car is driving")


class SportsCar(Car):

    def turbo(self):
        print("Turbo mode ON")


bmw = SportsCar()

bmw.start()
bmw.drive()
bmw.turbo()

str1 = "Hello, World!"
print(len(str1))
```

---

## 4. Hierarchical Inheritance

Multiple child classes inherit from one parent.

```text
    A
   / \
  B   C
```

```python
class Employee:

    def work(self):
        print("Employee is working")


class Developer(Employee):

    def code(self):
        print("Writing code")


class Tester(Employee):

    def test(self):
        print("Testing application")


dev = Developer()
tester = Tester()

dev.work()
dev.code()

tester.work()
tester.test()
```

---

## 5. Hybrid Inheritance

Combination of multiple inheritance types.

```text
    A               A
   / \             / \
  B   C    or     B   C 
   \ /            |
    D             D
```

```python
class Device:

    def power_on(self):
        print("Device powered ON")


class Computer(Device):

    def compute(self):
        print("Computing...")


class Phone(Device):

    def call(self):
        print("Calling...")


class SmartDevice(Computer, Phone):

    def ai_feature(self):
        print("AI feature activated")


obj = SmartDevice()

obj.power_on()
obj.compute()
obj.call()
obj.ai_feature()
```

---

## Diamond Problem

The diamond problem occurs in multiple inheritance when a child class receives the same method from multiple parent paths.

```text
    A
   / \
  B   C
   \ /
    D
```

```python
class A:

    def show(self):
        print("Inside A")

class B(A):
    pass


class C(A):
    pass

class D(B, C):
    pass


d = D()
print(D.mro)
d.show()
```


Python resolves this using **MRO (Method Resolution Order)**.

MRO decides the order in which classes are searched.

```python
print(D.mro())
```

---

# 2. Abstraction

## Definition

> Showing only necessary details and hiding implementation.

We already use abstraction in Python daily without noticing it.

Example:

```python
numbers = [1, 2, 3]

print(len(numbers))
```

We use `len()` without knowing its internal implementation.

That is abstraction.

---

# Abstraction in OOPS

In OOPS, abstraction is achieved using abstract classes.

It provides a rule that child classes must implement certain methods.

---

## Why Do We Extend ABC?

We extend the `ABC` class because Python provides the `@abstractmethod` decorator inside it.

Without inheriting from `ABC`, we cannot properly create abstract methods.

---

## Why Do We Use @abstractmethod?

Because we want to force the child class to implement that method.

---

## Example Code

```python
from abc import ABC, abstractmethod


class Human(ABC):

    @abstractmethod
    def work(self):
        pass


class Engineer(Human):

    def work(self):
        print("Engineer writes code")


e = Engineer()
e.work()
```

---

# 3. Polymorphism

## Definition

Polymorphism means:

> Same function name but different functionality.

We use polymorphism because different classes may need the same method name but different behavior.

---

# Types of Polymorphism

1. Method Overriding
2. Operator Overloading
3. Duck Typing

---

## 1. Method Overriding

Child class changes the implementation of parent method.

```python
class Animal:

    def sound(self):
        print("Animal makes sound")


class Dog(Animal):

    def sound(self):
        print("Dog barks")


d = Dog()
d.sound()
```

---

## 2. Operator Overloading

Same operator behaves differently for different data types.

```python
print(10 + 20)

print("Hello " + "World")
```

### Output

```python
30
Hello World
```

`+` works differently for integers and strings.

---

## 3. Duck Typing

If an object behaves like expected, Python accepts it.

> "If it walks like a duck and talks like a duck, it is a duck."

```python
class Dog:

    def sound(self):
        print("Dog barks")


class Cat:

    def sound(self):
        print("Cat meows")


def make_sound(animal):
    animal.sound()


d = Dog()
c = Cat()

make_sound(d)
make_sound(c)
```

Python does not care about the object type.
It only checks whether the required method exists.

---

# 4. Encapsulation

## Definition

Encapsulation means restricting direct access to data.



## From Whom Are We Hiding Data?

Not mainly from users.

Mostly from developers and uncontrolled access inside the codebase.

---

## Why?

Because if every part of the application modifies data directly:

* debugging becomes difficult
* validation becomes impossible
* maintenance becomes messy
* accidental modification increases

So encapsulation controls how data is accessed.

---

## Important Reality

“Hiding data completely” is mostly a myth in Python.

Python follows:

> “We are all responsible developers.”

It mainly uses conventions.

---

## Example Code

```python
class BankAccount:

    def __init__(self, balance):
        self.__balance = balance

    def deposit(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance


account = BankAccount(1000)

account.deposit(500)

print(account.get_balance())
```

---

## Why Is This Useful?

Instead of modifying balance everywhere directly:

```python
account.balance = -100000
```

We control access through methods like:

```python
deposit()
withdraw()
```

This makes the application safer and easier to maintain.

---

# Conclusion

Object Oriented Programming helps us structure large applications using:

* reusable code
* real-world modeling
* controlled data access
* flexible architecture

The four principles:

* Inheritance
* Abstraction
* Polymorphism
* Encapsulation

form the foundation of scalable software systems.
