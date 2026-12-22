---
description: Rules and design patterns for solving recurring engineering problems in Python and JavaScript/TypeScript projects.
applyTo: "**/*.{py,js,jsx,mjs,cjs,ts,tsx}"
---

# GoF Design Patterns: Principles and Concepts

Each pattern describes a problem that occurs over and over again in our environment, and then describes the core of the solution to that problem, in such a way that you can use this solution a million times over, without ever doing it the same way twice. Use design patterns and principles as guides to implement consistent and reusable solutions.

## 1. Principles

1.1. **Open/closed principle**:
- States that classes, objects and methods should be open for extension and closed for modification.
- When building applications, make sure you write your classes or modules generically, so that whenever you need to extend the behavior of a class or object you do not have to change the class itself; instead, you make a simple extension of the class that implements the new behavior.
- In other words, to implement a new behavior you extend the abstract class instead of changing it.
- It helps keep compatibility with previous versions of the code, and existing classes are not changed.

1.2. **Inversion of control principle**:
- States that high-level modules should not depend on low-level modules.
- Both should depend on abstractions/templates, and not the other way around.
- Two modules should not be highly dependent on each other.
- High coupling stops prevailing as dependencies are eliminated, that is, the code becomes cohesive, with well-defined responsibilities.

1.3. **Interface segregation principle**:
- Clients should not be forced to depend on interfaces they do not use.
- Methods should be designed around features, so that the client does not have to implement methods it will not use.

1.4. **Single responsibility principle**:
- A class should have only one reason to exist, that is, each class must have a well-defined, single responsibility.
- A class should not do things that are another class's job.
- Give the class high cohesion.

1.5. **Substitution principle**:
- Derived classes must be able to fully replace their base classes.
- The derived class should be as similar as possible to the base class, so that it can replace the base class when needed.

## 2. Design Pattern Classification

Design patterns are programming-language-independent techniques for solving known problems using the principles above, making software reusable and modular.

A design pattern is a proven solution to a recurring problem in the development and maintenance of object-oriented software.

Patterns are divided into three categories: **Creational**, **Structural** and **Behavioral**.
- All patterns in these categories share a set of specific characteristics that motivate their categorization.
- Besides the categories, it is important to note that patterns can also be classified by their scope: **Class** or **Object**.
  - Class-scoped patterns use inheritance to compose or vary objects, keeping the system flexible.
  - Object-scoped patterns delegate their responsibilities to an object.

|Scope|Creational|Structural|Behavioral|
|------|---------|-----------|----------------|
|Class|Factory Method|Class Adapter|Interpreter, Template Method|
|Object|Abstract Factory, Builder, Prototype, Singleton|Object Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy|Observer, Chain of Responsibility, Command, Iterator, Mediator, Memento, State, Strategy, Visitor|

### 2.1. Creational Patterns

The main intent of creational patterns is to abstract the object creation process, that is, their instantiation.
- This way the system does not need to care about how the object is created, how it is composed or what its actual representation is.
- Saying that the system does not need to care about the instantiation means that if something changes at this point, the system as a whole is not affected.
- This is the well-known flexibility that design patterns pursue.

Class-scoped creational patterns use inheritance to ensure their flexibility.
- For example, the `Factory Method` pattern can create several subclasses to create the product.
- Object-scoped patterns, such as `Prototype`, delegate to an object (the prototype) the responsibility of instantiating new objects.

#### 2.1.1 Problem
- In an object-oriented system, creating certain objects can be an extremely complex task.
- Two problems stand out regarding object creation: defining which concrete class should be used to create the object, and defining how objects should be created and how they relate to other objects of the system.
- Following the encapsulation principle, this complexity must be isolated.

#### 2.1.2 Factory Method Pattern
- Encapsulate the choice of the concrete class used to create objects of a given type.
- Use a factory when the creation process of an object must be isolated in a single place.
- The factory can figure out by itself how to create the object, but it usually does not need much information to create it.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class AbstractFactory {
          <<abstract>>
          +create_product() AbstractProduct
      }
      class ConcreteFactory1 {
          +create_product() AbstractProduct
      }
      class ConcreteFactory2 {
          +create_product() AbstractProduct
      }

      class AbstractProduct {
          <<abstract>>
          +show_info()
      }
      class ConcreteProduct1A {
          +show_info()
      }
      class ConcreteProduct1B {
          +show_info()
      }
      class ConcreteProduct2A {
          +show_info()
      }
      class ConcreteProduct2B {
          +show_info()
      }

      Client ..> AbstractFactory : uses
      Client ..> AbstractProduct : uses

      AbstractFactory <|-- ConcreteFactory1
      AbstractFactory <|-- ConcreteFactory2
      AbstractProduct <|-- ConcreteProduct1A
      AbstractProduct <|-- ConcreteProduct1B
      AbstractProduct <|-- ConcreteProduct2A
      AbstractProduct <|-- ConcreteProduct2B

      ConcreteFactory1 ..> ConcreteProduct1A : creates
      ConcreteFactory1 ..> ConcreteProduct1B : creates
      ConcreteFactory2 ..> ConcreteProduct2A : creates
      ConcreteFactory2 ..> ConcreteProduct2B : creates
  ```
- Example:
  ```python
  > factory = Fiat()
  > car = factory.build_car(Fiat.UNO)
  > car.show_info()
  # Model: Uno
  # Manufacturer: Fiat

  > car = factory.build_car(Fiat.PALIO)
  > car.show_info()
  # Model: Palio
  # Manufacturer: Fiat

  > factory = Ford()
  > car = factory.build_car(Ford.KA)
  > car.show_info()
  # Model: Ka
  # Manufacturer: Ford

  > car = factory.build_car(Ford.FIESTA)
  > car.show_info()
  # Model: Fiesta
  # Manufacturer: Ford
  ```

#### 2.1.3 Abstract Factory Pattern
- Encapsulate the choice of the concrete classes used to create objects of several families.
- Creating families of objects with high flexibility!
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class AbstractFactory {
          <<abstract>>
          +create_product_a() AbstractProductA
          +create_product_b() AbstractProductB
      }
      class ConcreteFactory1 {
          +create_product_a() AbstractProductA
          +create_product_b() AbstractProductB
      }
      class ConcreteFactory2 {
          +create_product_a() AbstractProductA
          +create_product_b() AbstractProductB
      }

      class AbstractProductA {
          <<abstract>>
          +show_info()
      }
      class AbstractProductB {
          <<abstract>>
          +show_info()
      }
      class ConcreteProductA1 {
          +show_info()
      }
      class ConcreteProductA2 {
          +show_info()
      }
      class ConcreteProductB1 {
          +show_info()
      }
      class ConcreteProductB2 {
          +show_info()
      }

      Client ..> AbstractFactory : uses
      Client ..> AbstractProductA : uses
      Client ..> AbstractProductB : uses

      AbstractFactory <|-- ConcreteFactory1
      AbstractFactory <|-- ConcreteFactory2
      AbstractProductA <|-- ConcreteProductA1
      AbstractProductA <|-- ConcreteProductA2
      AbstractProductB <|-- ConcreteProductB1
      AbstractProductB <|-- ConcreteProductB2

      ConcreteFactory1 ..> ConcreteProductA1 : creates
      ConcreteFactory1 ..> ConcreteProductB1 : creates
      ConcreteFactory2 ..> ConcreteProductA2 : creates
      ConcreteFactory2 ..> ConcreteProductB2 : creates
  ```
- Example:
  ```python
  > factory = Fiat()
  > sedan = factory.build_sedan_car(Fiat.SIENA)
  > sedan.show_info()
  # Model: Grand Siena
  # Manufacturer: Fiat
  # Category: Sedan

  > economy = factory.build_economy_car(Fiat.PALIO)
  > economy.show_info()
  # Model: Palio
  # Manufacturer: Fiat
  # Category: Economy

  > factory = Ford()
  > sedan = factory.build_sedan_car(Ford.KA_SEDAN)
  > sedan.show_info()
  # Model: Ka Sedan
  # Manufacturer: Ford
  # Category: Sedan

  > economy = factory.build_economy_car(Ford.KA)
  > economy.show_info()
  # Model: Ka
  # Manufacturer: Ford
  # Category: Economy
  ```

#### 2.1.4 Builder Pattern
- Separate the construction process of an object from its representation and allow creating it step by step.
- We usually use a builder when we need to pass a lot of information to the logic that assembles the object.
- Use it whenever an object is complex to create, has many attributes or has a complicated creation logic: all of that can be hidden inside a Builder.
- Building the product step by step!
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class Director {
          -builder: AbstractBuilder
          +Director(builder: AbstractBuilder)
          +build_product()
          +get_product() AbstractProduct
      }

      class AbstractBuilder {
          <<abstract>>
          -product: AbstractProduct
          +step1()
          +step2()
          +get_product() AbstractProduct
      }
      class ConcreteBuilder1 {
          +step1()
          +step2()
      }
      class ConcreteBuilder2 {
          +step1()
          +step2()
      }

      class AbstractProduct {
          <<abstract>>
          +show_info()
      }
      class ConcreteProductA1 {
          +show_info()
      }
      class ConcreteProductB1 {
          +show_info()
      }
      class ConcreteProductA2 {
          +show_info()
      }
      class ConcreteProductB2 {
          +show_info()
      }

      Client ..> Director : uses
      Director *--> AbstractBuilder
      AbstractBuilder *--> AbstractProduct

      AbstractBuilder <|-- ConcreteBuilder1
      AbstractBuilder <|-- ConcreteBuilder2
      AbstractProduct <|-- ConcreteProductA1
      AbstractProduct <|-- ConcreteProductB1
      AbstractProduct <|-- ConcreteProductA2
      AbstractProduct <|-- ConcreteProductB2

      ConcreteBuilder1 ..> ConcreteProductA1 : creates
      ConcreteBuilder1 ..> ConcreteProductB1 : creates
      ConcreteBuilder2 ..> ConcreteProductA2 : creates
      ConcreteBuilder2 ..> ConcreteProductB2 : creates
  ```
- Example:
  ```python
  > invoice = (
  >     InvoiceBuilder()
  >     .with_company_name('FHSA Limitada')
  >     .with_cnpj('01292939494999')
  >     .with_items(items)
  >     .build()
  > )
  # Invoice built with builder: FHSA Limitada
  ```

#### 2.1.5 Prototype Pattern
- Allow creating new objects by copying existing objects.
- For example, from a Palio object we can have a used Palio, a new Palio and a Palio Weekend.
- Creating objects by copying an instance!
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class AbstractPrototype {
          <<abstract>>
          +clone() AbstractPrototype
      }
      class ConcretePrototype1 {
          +clone() AbstractPrototype
      }
      class ConcretePrototype2 {
          +clone() AbstractPrototype
      }

      Client ..> AbstractPrototype : uses
      AbstractPrototype <|-- ConcretePrototype1
      AbstractPrototype <|-- ConcretePrototype2
  ```
- Example:
  ```python
  > campaign = Campaign("K19", "21/08/2023")
  > campaign.print()
  # --------------
  # Campaign name: K19
  # Due date: 21/08/2023
  # --------------

  > campaign_clone = campaign.clone()
  > campaign_clone.print()
  # --------------
  # Campaign name: Copy of campaign - K19
  # Due date: 21/08/2023
  # --------------
  ```

#### 2.1.6 Singleton Pattern
- Allow creating a single instance of a class and provide a way to retrieve it.
- The Singleton helps us have a single instance of the object throughout the system.
- Centralizing and sharing resources!
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class Singleton {
          -instance: Singleton$
          -Singleton()
          +get_instance() Singleton$
      }

      Client ..> Singleton : uses
  ```
- Example:
  ```python
  > configuration = Configuration.get_instance()
  > configuration.get_property("time-zone")
  # America/Sao_Paulo
  > configuration.get_property("currency-code")
  # BRL

  > configuration2 = Configuration()
  # ValueError: The configuration already exists! Use get_instance()
  ```

#### 2.1.7 Multiton Pattern
- Very similar to the Singleton.
- Allow creating a limited number of instances of a given class and provide a way to retrieve them.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class Multiton {
          -instances: List~Multiton~$
          -Multiton()
          -build_multiton() void$
          +get_instance(name: str) Multiton$
      }

      Client ..> Multiton : uses
  ```
- Example:
  ```python
  > theme_fire1 = Theme.get_instance(Theme.FIRE)
  > theme_fire2 = Theme.get_instance(Theme.FIRE)
  # Theme fire1 is the same as theme fire2

  > theme_sky = Theme.get_instance(Theme.SKY)
  # Theme FIRE is different from theme SKY
  ```

#### 2.1.8 Object Pool Pattern
- Enables reusing objects.
- A typical situation where limited resources must be reused is a restaurant. The restaurant does not buy new tables as customers arrive; the tables are reused by new customers as soon as they are freed.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class AbstractPool {
          <<abstract>>
          +acquire(identifier: int) Product
          +release(identifier: int) void
      }
      class ConcretePool1 {
          -available_products: List~Product1~
          -busy_products: List~Product1~
          +acquire(identifier: int) Product1
          +release(identifier: int) Product1
      }
      class ConcretePool2 {
          -available_products: List~Product2~
          -busy_products: List~Product2~
          +acquire(identifier: int) Product2
          +release(identifier: int) Product2
      }

      class Product1
      class Product2

      Client ..> AbstractPool : uses
      AbstractPool <|-- ConcretePool1
      AbstractPool <|-- ConcretePool2
      ConcretePool1 o--> Product1
      ConcretePool2 o--> Product2
  ```
- Example:
  ```python
  > shared_table = SharedTable()
  > shared_table.acquire(7)
  # Table acquired: 7
  > shared_table.acquire(7)
  # Table number 7 is currently occupied
  > shared_table.release(7)
  # Table released: 7
  > shared_table.release(7)
  # Table number 7 has already been released and is available
  ```

### 2.2 Structural Patterns
- Structural patterns are concerned with how classes and objects are composed, that is, with their structure.
- The goal of these patterns is to ease the system design by identifying ways to relate entities, freeing the developer from this concern.
- Class-scoped patterns use inheritance to compose implementations or interfaces.
- The Adapter pattern, for example, can define a new interface to adapt two existing ones, so a new class is created to adapt one interface to another.
- Object-scoped patterns use object composition to define a structure.
- For example, the Composite pattern (explicitly) defines a hierarchical structure for primitive and composite classes in an object.

#### 2.2.1 Problem
- The interactions between the objects of a system can create strong dependencies between these elements.
- These dependencies increase the complexity of eventual changes in how the system works.
- Consequently, the maintenance cost increases.
- The following patterns reduce the coupling between the objects of an object-oriented system.

#### 2.2.2 Adapter Pattern:
- Allow an object to be replaced by another one that, despite performing the same task, has a different interface.
- The idea of the Adapter is to hide some "mess", or to adapt something that is different and does not match the current system.
- It is very common for the Adapter interface to be predefined and to already exist in the system.
- It aims to adapt a set of existing classes to another interface, the one required by the other system.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class LegacySystem {
          +operation()
      }
      class Adapter {
          -new_system: NewSystem
          +operation()
      }
      class NewSystem {
          +new_operation()
      }

      Client ..> LegacySystem : uses
      LegacySystem <|-- Adapter
      Adapter o--> NewSystem
  ```
- Example:
  ```python
  # Adapts the LegacyTimeClock to the NewTimeClock
  > time_clock = TimeClockAdapter()
  > employee = Employee("Marcelo Adnet")
  > time_clock.register_entry(employee)
  # Entry: Marcelo Adnet at 14:18
  > time_clock.register_exit(employee)
  # Exit: Marcelo Adnet at 14:18
  ```

#### 2.2.3 Bridge Pattern (To improve):
- Separate an abstraction from its representation, so that both can vary and produce different kinds of objects.
- The idea of the Bridge is precisely to be a bridge between two worlds/systems.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class Abstraction {
          <<abstract>>
          #implementor: Implementor
          +Abstraction(implementor: Implementor)
          +operations()
          +operation()
      }
      class RefinedAbstraction1 {
          +RefinedAbstraction1(implementor: Implementor)
          +operation()
      }
      class RefinedAbstraction2 {
          +RefinedAbstraction2(implementor: Implementor)
          +operation()
      }

      class Implementor {
          <<interface>>
          +operations()
      }
      class ConcreteImplementor1 {
          +operations()
      }
      class ConcreteImplementor2 {
          +operations()
      }

      Client ..> Abstraction : uses
      Abstraction <|-- RefinedAbstraction1
      Abstraction <|-- RefinedAbstraction2
      Abstraction o--> Implementor
      Implementor <|-- ConcreteImplementor1
      Implementor <|-- ConcreteImplementor2
  ```
- Example:
  ```python
  > window = DialogWindow(LinuxWindow())
  > window.draw()
  # Dialog Window - Linux window
  # Yes button - Linux button
  # No button - Linux button
  # Cancel button - Linux button

  > window = AlertWindow(LinuxWindow())
  > window.draw()
  # Alert Window - Linux window
  # OK - Linux button

  > window = DialogWindow(WindowsWindow())
  > window.draw()
  # Dialog Window - Windows window
  # Yes button - Windows button
  # No button - Windows button
  # Cancel button - Windows button

  > window = AlertWindow(MacWindow())
  > window.draw()
  # Alert Window - Mac window
  # OK - Mac button
  ```

#### 2.2.4 Composite Pattern:
- Group objects that are part of a part-whole relationship so that they can be treated without distinction.
- A good example is a folder structure forming a tree, in which a folder has many files but a file cannot contain other files.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class AbstractComponent {
          <<interface>>
          +operation()
      }
      class ConcreteComponent {
          +operation()
      }
      class CompositeComponent {
          -components: List~AbstractComponent~
          +operation()
          +add(component: AbstractComponent)
          +remove(component: AbstractComponent)
      }

      AbstractComponent <|.. ConcreteComponent
      AbstractComponent <|.. CompositeComponent
      CompositeComponent o--> AbstractComponent
  ```
- Example:
  ```python
  > leg1 = Walking("Go to the intersection of Av. Rebouças and Av. Brigadeiro Faria", 500)
  > leg2 = Driving("Go to the intersection of Av. Brigadeiro and Av. Cidade Jardim", 1500)
  > leg3 = Driving("Turn right onto Marginal Pinheiros", 500)

  > route1 = Route()
  > route1.add(leg1)
  > route1.add(leg2)
  > route1.print()
  # Go walking:
  # Go to the intersection of Av. Rebouças and Av. Brigadeiro Faria
  # The distance traveled will be 500 meters

  # Go by car:
  # Go to the intersection of Av. Brigadeiro and Av. Cidade Jardim
  # The distance traveled will be 1500 meters

  > route2 = Route()
  > route2.add(route1)
  > route2.add(leg3)
  > route2.print()
  # Go walking:
  # Go to the intersection of Av. Rebouças and Av. Brigadeiro Faria
  # The distance traveled will be 500 meters

  # Go by car:
  # Go to the intersection of Av. Brigadeiro and Av. Cidade Jardim
  # The distance traveled will be 1500 meters

  # Go by car:
  # Turn right onto Marginal Pinheiros
  # The distance traveled will be 500 meters
  ```

#### 2.2.5 Decorator Pattern:
- Add functionality to an object dynamically.
- Use it whenever we notice behaviors that can be composed of behaviors of other classes in the same hierarchy, e.g. taxes, which can be composed of other taxes.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class AbstractComponent {
          <<abstract>>
          +operation()
      }
      class ConcreteComponent {
          +operation()
      }
      class AbstractDecorator {
          <<abstract>>
          -component: AbstractComponent
          +AbstractDecorator(component: AbstractComponent)
          +operation()
      }
      class ConcreteDecorator1 {
          +ConcreteDecorator1(component: AbstractComponent)
          +operation()
      }
      class ConcreteDecorator2 {
          +ConcreteDecorator2(component: AbstractComponent)
          +operation()
      }

      AbstractComponent <|-- ConcreteComponent
      AbstractComponent <|-- AbstractDecorator
      AbstractDecorator o--> AbstractComponent
      AbstractDecorator <|-- ConcreteDecorator1
      AbstractDecorator <|-- ConcreteDecorator2
  ```
- Example:
  ```python
  > cocktail = Cachaca()
  > cocktail.get_name()
  > cocktail.get_price()
  # Cachaça = 1.5

  > cocktail = Juice(cocktail)
  > cocktail.get_name()
  > cocktail.get_price()
  # Cachaça + Juice = 3.5

  > cocktail = Sugar(cocktail)
  > cocktail.get_name()
  > cocktail.get_price()
  # Cachaça + Juice + Sugar = 4.0
  ```

#### 2.2.6 Facade Pattern:
- Provide a simplified interface to use several interfaces of a subsystem.
- The Facade creates a friendly interface so that clients can consume subsystems (or services).
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class Facade {
          #component_a: ComponentA
          #component_b: ComponentB
          #component_c: ComponentC
          +initialize_components()
          +operation()
      }

      class ComponentA {
          +operation()
      }
      class ComponentB {
          +operation()
      }
      class ComponentC {
          +operation()
      }

      Client ..> Facade : uses
      Facade ..> ComponentA : uses
      Facade ..> ComponentB : uses
      Facade ..> ComponentC : uses
  ```
- Example:
  ```python
  > system = SystemFacade()
  > system.initialize_subsystems()
  # Colors configured
  # Resolution configured
  # Joystick configured
  # Keyboard configured
  # Channels configured
  # Frequency configured
  # Volume configured

  > system.render_image("Image.png")
  > system.play_audio("test.mp3")
  > system.read_input()
  # Image: Image.png
  # Playing: test.mp3
  # Input working
  ```

#### 2.2.7 Flyweight Pattern (To improve):
- Efficiently share objects that are used in large quantities.
- A Flyweight is useful when there are many instances of the same object spread through the system and we need to save resources.
- To do so, the Flyweight uses a modified factory that stores these instances.
- The difference between the Singleton and the Flyweight is that the Flyweight guarantees a single instance for each of several elements. It is a "bigger singleton".
- Graphical applications often use this pattern, since they have many repeated objects.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class FlyweightFactory {
          <<abstract>>
          #components: List~AbstractComponent~
          +get_component() AbstractComponent
      }

      class AbstractComponent {
          <<interface>>
          +operation()
      }
      class ConcreteComponent1 {
          +operation()
      }
      class ConcreteComponent2 {
          +operation()
      }

      Client ..> FlyweightFactory : uses
      Client ..> ConcreteComponent1 : uses
      Client ..> ConcreteComponent2 : uses
      FlyweightFactory o--> AbstractComponent
      AbstractComponent <|-- ConcreteComponent1
      AbstractComponent <|-- ConcreteComponent2
  ```
- Example:
  ```python
  > factory = FlyweightFactory()
  > factory.get_player(factory.sprites['SCENARIO_1']).draw_image(Point(0, 0))
  # scenario1.png drawn!
  # At point (0, 0)!

  > factory.get_player(factory.sprites['PLAYER']).draw_image(Point(10, 10))
  # player.png drawn!
  # At point (10, 10)!

  > factory.get_player(factory.sprites['ENEMY_1']).draw_image(Point(100, 10))
  # enemy1.png drawn!
  # At point (100, 10)!

  > factory.get_player(factory.sprites['ENEMY_1']).draw_image(Point(120, 10))
  # enemy1.png drawn!
  # At point (120, 10)!

  > factory.get_player(factory.sprites['ENEMY_2']).draw_image(Point(140, 11))
  # enemy2.png drawn!
  # At point (140, 11)!
  ```

#### 2.2.8 Proxy Pattern:
- Control the calls to an object through another object with the same interface.
- It is usually used to protect and hide a specific object, using a proxy to access it.
- Diagram:
  ```mermaid
  classDiagram
      direction TB

      class Client

      class AbstractComponent {
          <<interface>>
          +operation1()
          +operation2()
      }
      class ProxyComponent {
          -component: RealComponent
          +ProxyComponent(component: RealComponent)
          +operation1()
          +operation2()
          -operation3()
      }
      class RealComponent {
          +operation1()
          +operation2()
      }

      Client ..> AbstractComponent : uses
      AbstractComponent <|.. ProxyComponent
      AbstractComponent <|.. RealComponent
  ```
- Example:
  ```python
  > account = Account()
  > account_proxy = AccountProxy(account)
  > account_proxy.deposit(500)
  > print("Balance:", account_proxy.balance)
  # Making a deposit of 500
  # Deposit of 500 completed successfully.
  # Checking balance...
  # Balance: 500.0

  > account_proxy.withdraw(59)
  > print("Balance:", account_proxy.balance)
  # Making a withdrawal of 59
  # Withdrawal of 59 completed successfully.
  # Checking balance...
  # Balance: 441.0
  ```

### 2.3 Behavioral Patterns
- Behavioral patterns act on how responsibilities are assigned to entities, that is, on how the entities behave.
- These patterns ease the communication between objects, distributing responsibilities and defining the internal communication.
- Class-scoped patterns use inheritance to distribute behavior.
- A good example is the Template Method pattern, which provides a default algorithm (behavior) and lets subclasses define some points of its execution.
- Object-scoped patterns compose objects to define the communication, such as the Mediator pattern, which defines an object that handles many-to-many communication.

#### 2.3.1 Chain of Responsibility
- Used to get rid of decision structures, avoiding coupling by passing a request along a chain of handlers until one of them handles it.
- Diagram:
  ```mermaid
  classDiagram
      direction TB

      class Client

      class AbstractHandler {
          <<abstract>>
          +set_next(handler: AbstractHandler) void
          +operation()
      }
      class ConcreteHandler1 {
          +operation()
      }
      class ConcreteHandler2 {
          +operation()
      }

      Client ..> AbstractHandler : uses
      AbstractHandler <|-- ConcreteHandler1
      AbstractHandler <|-- ConcreteHandler2
      ConcreteHandler2 o--> AbstractHandler : successor
  ```
- Example:
  ```python
  > cart = Cart()
  > cart.add_item(Item('item01', 100))
  > cart.add_item(Item('item02', 100))
  > cart.add_item(Item('item03', 100))
  > cart.add_item(Item('item04', 100))
  > cart.add_item(Item('item05', 100))

  > print(cart.total_value)
  # 500.0

  > calculator = DiscountCalculator()
  > discount = calculator.calculate(cart)
  > print('Discount:', discount)
  # Discount: 50.0
  ```

#### 2.3.2 Command
- Control the calls to a given component by modeling each request as an object. Allow operations to be undone, queued or logged.
- Diagram:
  ```mermaid
  classDiagram
      direction TB

      class Client

      class Invoker {
          -commands: List~AbstractCommand~
          +add(command: AbstractCommand) void
          +execute() void
      }

      class AbstractCommand {
          <<interface>>
          +execute() void
      }
      class ConcreteCommand1 {
          -receiver: Receiver
          +execute() void
      }
      class ConcreteCommand2 {
          -receiver: Receiver
          +execute() void
      }

      class Receiver {
          +command1()
          +command2()
      }

      Client ..> Invoker : uses
      Invoker "1" o--> AbstractCommand
      AbstractCommand <|.. ConcreteCommand1
      AbstractCommand <|.. ConcreteCommand2
      ConcreteCommand1 "1" o--> Receiver
      ConcreteCommand2 "1" o--> Receiver
  ```
- Example:
  ```python
  > player = Player()

  > command_list = CommandList()
  > command_list.add(Play(player, "song.mp3"))
  > command_list.add(VolumeUp(player, 3))
  > command_list.add(VolumeDown(player, 2))
  > command_list.execute()

  # Playing the song: song.mp3
  # Turning the volume up by 3 levels
  # Turning the volume down by 2 levels
  ```

#### 2.3.3 Interpreter
- Recognizing patterns is a very hard problem; however, when we can formulate a grammar for the problem, the solution becomes much easier. Once the grammar and its rules are defined, the Interpreter pattern can be used to build a structure that interprets the commands.
- Diagram:
  ```mermaid
  classDiagram
      direction TB

      class Client
      class Context

      class AbstractInterpreter {
          <<abstract>>
          +interpret()
      }
      class ConcreteInterpreter1 {
          +interpret()
      }
      class ConcreteInterpreter2 {
          +interpret()
      }

      Client ..> Context : uses
      Client ..> AbstractInterpreter : uses
      AbstractInterpreter <|-- ConcreteInterpreter1
      AbstractInterpreter <|-- ConcreteInterpreter2
      ConcreteInterpreter2 *--> AbstractInterpreter
  ```
- Example:
  ```python
  > roman_number = "CXCIV"
  > context = Context(roman_number)

  > interpreter = Interpreter()
  > interpreter.add_grammar(FourDigitRoman())
  > interpreter.add_grammar(ThreeDigitRoman())
  > interpreter.add_grammar(TwoDigitRoman())
  > interpreter.add_grammar(OneDigitRoman())
  > interpreter.interpret(context)

  > print(roman_number + " = " + str(context.result))
  # CXCIV = 194
  ```

#### 2.3.4 Iterator
- Provide an efficient way to sequentially traverse the elements of a collection without exposing its internal structure.
- Diagram:
  ```mermaid
  classDiagram
      direction TB

      class Client

      class Aggregate {
          <<interface>>
          +create_iterator()
      }
      class ConcreteAggregate1 {
          +create_iterator()
      }
      class ConcreteAggregate2 {
          +create_iterator()
      }

      class Iterator {
          <<interface>>
          +first() void
          +next() void
          +back() void
          +count() int
          +is_done() bool
          +current_item()
      }
      class ConcreteIterator1
      class ConcreteIterator2

      Client ..> Aggregate : uses
      Client ..> Iterator : uses
      Aggregate <|.. ConcreteAggregate1
      Aggregate <|.. ConcreteAggregate2
      Iterator <|.. ConcreteIterator1
      Iterator <|.. ConcreteIterator2
      ConcreteAggregate1 o--> ConcreteIterator1
      ConcreteAggregate2 o--> ConcreteIterator2
  ```
- Example:
  ```python
  > sports_channels = Sports()
  > iterator = sports_channels.create_iterator()
  > print("Sports channels:")
  > while not iterator.is_done():
  >     print(iterator.current_channel())
  >     iterator.next()

  # Sports channels:
  # Live Sports
  # Basketball 2011
  # Italian League
  # Spanish League
  # Brazilian League

  > movie_channels = Movies()
  > iterator = movie_channels.create_iterator()
  > print("\nMovie channels:")
  > while not iterator.is_done():
  >     print(iterator.current_channel())
  >     iterator.next()

  # Movie channels:
  # Netflix
  # Online Movies
  # Tela Quente
  # Sessão da Tarde
  ```

#### 2.3.5 Mediator
- When a many-to-many relationship is needed, a good practice is to create an intermediate object and let it relate one entity to many others and vice versa.
- Diagram:
  ```mermaid
  classDiagram
      direction TB

      class Mediator {
          <<interface>>
      }
      class ConcreteMediator1
      class ConcreteMediator2

      class Colleague {
          <<abstract>>
      }
      class ConcreteColleague1
      class ConcreteColleague2

      Mediator ..> Colleague : calls
      Colleague ..> Mediator : calls
      Mediator <|.. ConcreteMediator1
      Mediator <|.. ConcreteMediator2
      Colleague <|-- ConcreteColleague1
      Colleague <|-- ConcreteColleague2
  ```
- Example:
  ```python
  > mediator = MessageMediator()

  > android = Android(mediator)
  > ios = IOS(mediator)

  > mediator.add(android)
  > mediator.add(ios)

  > android.send_message("Hi, I am Android")
  # IOS received: Hi, I am Android
  > ios.send_message("Hello Android, I am iOS")
  # Android received: Hello Android, I am iOS
  ```

#### 2.3.6 Observer
- Define an efficient mechanism to react to changes made to certain objects.
- Diagram:
  ```mermaid
  classDiagram
      direction TB

      class AbstractSubject {
          <<interface>>
          +observers: List~Observer~
          +register_observer(observer: Observer) void
          +remove_observer(observer: Observer) void
          +set_state(value) void
      }
      class ConcreteSubject1
      class ConcreteSubject2

      class Observer {
          <<interface>>
          +notify_change(subject: AbstractSubject) void
      }
      class ConcreteObserver1
      class ConcreteObserver2

      AbstractSubject ..> Observer : calls
      Observer ..> AbstractSubject : calls
      AbstractSubject <|.. ConcreteSubject1
      AbstractSubject <|.. ConcreteSubject2
      Observer <|.. ConcreteObserver1
      Observer <|.. ConcreteObserver2
  ```
- Example:
  ```python
  > items = [
  >     Item('Item A', 100),
  >     Item('Item B', 200)
  > ]

  > invoice = Invoice(
  >     company_name="FHSA Limitada",
  >     cnpj="0123445569705",
  >     items=items,
  >     observers=[print_invoice, send_by_email, save_to_database]
  > )

  # Printing invoice 0123445569705
  # Sending invoice 0123445569705 by email
  # Saving invoice 0123445569705 to the database
  ```

#### 2.3.7 State
- Change the behavior of an object according to the state it is in.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class Context {
          -state: State
          +state1() void
          +state2() void
      }

      class State {
          <<interface>>
          +state1() State
          +state2() State
      }
      class ConcreteState1 {
          +state1() State
          +state2() State
      }
      class ConcreteState2 {
          +state1() State
          +state2() State
      }

      Client ..> Context : uses
      Context o--> State
      State <|-- ConcreteState1
      State <|-- ConcreteState2
  ```
- Example:
  ```python
  > mario = Mario()
  > mario.take_mushroom()
  # Mario got big
  > mario.take_feather()
  # Mario earned 1000 points
  > mario.take_damage()
  # Mario was hit
  # Mario is small again
  > mario.take_flower()
  # Mario earned 1000 points
  > mario.take_damage()
  # Mario was hit
  # Mario is small again
  ```

#### 2.3.8 Strategy
- Allow the algorithms used to solve a given problem to vary in a simple way.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Client

      class Context {
          -strategy: Strategy
          +Context()
          +get_strategy()
      }

      class Strategy {
          <<interface>>
          +strategy(context: Context)
      }
      class ConcreteStrategy1 {
          +strategy(context: Context)
      }
      class ConcreteStrategy2 {
          +strategy(context: Context)
      }

      Client ..> Context : uses
      Context o--> Strategy
      Strategy <|-- ConcreteStrategy1
      Strategy <|-- ConcreteStrategy2
  ```
- Example:
  ```python
  > employee1 = Employee(Employee.DEVELOPER, 2100)
  > print("Developer salary:", employee1.calculate_salary_with_tax())
  # Developer salary: 1785.0

  > employee2 = Employee(Employee.DBA, 1700)
  > print("DBA salary:", employee2.calculate_salary_with_tax())
  # DBA salary: 1530.0

  > employee3 = Employee(Employee.MANAGER, 1700)
  > print("Manager salary:", employee3.calculate_salary_with_tax())
  # Manager salary: 1445.0
  ```

#### 2.3.9 Template Method
- Define the order in which certain steps must be performed to solve a problem, and allow those steps to be performed in different ways depending on the situation.
- Diagram:
  ```mermaid
  classDiagram
      direction TB

      class AbstractClass {
          <<abstract>>
          +template() void
          +operation1()
          +operation2()
      }
      class ConcreteClass1 {
          +operation1()
          +operation2()
      }
      class ConcreteClass2 {
          +operation1()
          +operation2()
      }

      AbstractClass <|-- ConcreteClass1
      AbstractClass <|-- ConcreteClass2
  ```
- Example:
  ```python
  > exam = Navy()
  > exam.execute()
  # Navy theoretical test completed!
  # Navy practical test completed!
  # Navy psychological test completed!
  # Navy medical exam completed!
  # Navy physical endurance test completed!

  > exam = AirForce()
  > exam.execute()
  # Air Force theoretical test completed!
  # Air Force practical test completed!
  # Air Force psychological test completed!
  # Air Force medical exam completed!
  # Air Force physical endurance test completed!
  ```

#### 2.3.10 Visitor
- Allow specific updates on a collection of objects according to the particular type of each updated object. Usually, when we have a tree and need to navigate it in an organized way, we can use a Visitor.
- Diagram:
  ```mermaid
  classDiagram
      direction TB

      class Client
      class ObjectStructure

      class Visitor {
          <<interface>>
          +visit_element_a() void
          +visit_element_b() void
      }
      class ConcreteVisitor1 {
          +visit_element_a() void
          +visit_element_b() void
      }
      class ConcreteVisitor2 {
          +visit_element_a() void
          +visit_element_b() void
      }

      class Element {
          <<interface>>
          +accept() void
      }
      class ConcreteElement1 {
          +accept() void
      }
      class ConcreteElement2 {
          +accept() void
      }

      Client ..> Visitor : uses
      Client ..> ObjectStructure : uses
      ObjectStructure o--> Element
      Visitor <|.. ConcreteVisitor1
      Visitor <|.. ConcreteVisitor2
      Element <|.. ConcreteElement1
      Element <|.. ConcreteElement2
  ```
- Example:
  ```python
  > printer = Printer()
  > left_expression = Sum(Number(10), Number(20))
  > right_expression = Subtraction(Number(5), Number(2))
  > left_expression = Sum(left_expression, right_expression)
  > result = Sum(left_expression, Number(7))
  > dividend = Multiplication(result, Number(2))
  > result = Division(dividend, Number(10))
  > print("{0} = {1}".format(
  >     result.accept(printer),
  >     result.execute()
  > ))
  # (((((10 + 20) + (5 - 2)) + 7) x 2)/10) = 8.0
  ```

#### 2.3.11 Memento
- Without violating encapsulation, capture and externalize the internal state of an object, so that the object can be restored to that state later.
- Diagram:
  ```mermaid
  classDiagram
      direction LR

      class Originator {
          -caretaker: Caretaker
          -state: Type
          +get_memento() Memento
          +set_memento(memento: Memento) void
      }

      class Caretaker {
          -states: List~Memento~
          +get_last_saved_state() Memento
          +add_memento(memento: Memento) void
      }

      class Memento {
          -state: Type
          +get_state() Type
          +set_state(state: Type) void
      }

      Caretaker ..> Originator
      Originator ..> Memento
      Caretaker o--> Memento
  ```
- Example:
  ```python
  text = Text()
  text.write_text("First line of the text\n")
  text.write_text("Second line of the text\n")
  text.write_text("Third line of the text\n")
  text.show_text()
  # Third line of the text

  text.undo_write()
  text.show_text()
  # Second line of the text

  text.undo_write()
  text.show_text()
  # First line of the text
  ```

## 3. Application guide

Use this section to decide **when** and **which** pattern to apply when planning, implementing or reviewing code. It complements `code.instructions.md` (style) and `quality.instructions.md` (defensive programming and SOLID).

### 3.1. When to apply a pattern

- Apply a pattern only when it solves a problem **present** in the requirement: behavior variation (providers, types, plans), chained rules, state transitions, several side effects of the same event, an external integration or complex object creation.
- Before creating an abstraction, look for an existing one in the project and **extend it** (open/closed): a new concrete implementation + its registration in the factory, without changing the code that consumes it.
- No speculative abstractions: with a single implementation and no variation expected in the requirement, prefer a simple function or class. Extract the abstraction when the second variation appears.
- Prefer composition over inheritance; at most 2 levels of inheritance below the abstraction.
- Define contracts with `ABC` (when there is shared behavior or fixed steps) or `typing.Protocol` (structural contract, without inheritance) in Python, and with `interface`/`type` or abstract classes in TypeScript.
- Inject dependencies (constructor, function parameters or the framework's injection mechanism) so that implementations can be replaced by fakes in tests; do not instantiate external clients inside business rules.
- Name classes after their role when it helps readability (`...Strategy`, `...Adapter`, `...Factory`, `...Decorator`, `...Observer`, `...Builder`, `...Facade`, `...Command`, `...Chain`).

### 3.2. Code signals → recommended pattern

| Signal / problem | Pattern | Typical examples |
| --- | --- | --- |
| `if/elif`/`match`/`switch` per provider, type, model or plan choosing the algorithm | **Strategy** (+ a registry to choose it) | Price or discount calculation, export formats |
| External SDK or API with a contract different from the domain | **Adapter** behind an interface | Payment gateway, cloud storage, e-mail or LLM provider |
| Choosing the concrete implementation by configuration, feature flag, country or key | **Factory Method** / registry | `GatewayFactory`, map of handlers by type |
| Cross-cutting concerns around an operation (tracing, metrics, retry, cache, rate limit) | **Decorator** | Python decorators, higher-order functions or wrappers in JS |
| A flow with fixed steps in which only some steps change per variant | **Template Method** | Authentication with several providers, file importers |
| A sequence of validations, eligibility rules or failure handlers in which each step may stop or pass it on | **Chain of Responsibility** | Eligibility rules, middlewares, failure recovery |
| Several independent reactions to the same event (notification, e-mail, metrics, audit) | **Observer** | Event emitters, domain events |
| An operation that must be queued, re-executed or composed into a pipeline | **Command** (+ **Composite**) | Background jobs, processing pipelines |
| Building a payload/request with many optional fields or validations | **Builder** | Request or query builders |
| A controller or component orchestrating several subsystems (billing, queue, logs) | **Facade** | A service or hook that exposes a single use case |
| An entity whose rules change according to its status (order, subscription, ticket) | **State** or a transition matrix | Map of allowed status transitions |
| Access to an object that needs control (permission, quota, lazy loading) | **Proxy** | — |
| An expensive shared resource (HTTP client, configuration) | **Singleton** at module level or a cache, without global mutable state | — |

### 3.3. Where each responsibility lives

Follow the layers that the project already uses. As a reference:

- **Schema / DTO**: validates input and output. **Route / handler**: thin, only authentication, dependencies and the controller call. **Controller / service**: orchestrates the use case (it may use a Facade). **Integration layer**: external services, cross-cutting rules and the pattern abstractions.
- In frontends, components render, hooks/composables hold the stateful logic and services call the APIs.
- An abstraction used by more than one application lives in a shared library; one specific to a project lives in that project, next to its module (`<module>/strategies/`, `<module>/chains/`, `<module>/observers/`).
- Each concrete implementation of a pattern is a unit that can be tested in isolation (unit test), in addition to the integration tests of the flow.

### 3.4. Anti-patterns to avoid

- **God class / controller**: a class or function that validates, calculates, persists, integrates and notifies at the same time.
- **Pattern without a problem**: an interface with a single implementation and no expected variation, a factory that always returns the same class, layers that only forward calls.
- **`if/elif` chains per type** that grow with every new variant (use Strategy/Factory).
- **Direct calls to an external SDK** inside a controller, route or component (use an Adapter in the integration layer).
- **Duplicated cross-cutting logic** (retry, tracing, logs) in every method (use a Decorator).
- **Singleton with mutable state** shared between requests or tests.
- **Deep inheritance** or subclasses that break the contract of the base class (violates the Liskov substitution principle).
