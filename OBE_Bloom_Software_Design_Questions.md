# OBE-Based Question Set (Bloom's Taxonomy): Software Design

**Name:** Shayla Akter | **ID:** IT24022
**Course:** Software Engineering (Software Design module) | **Course code:** ____________
**Source material:** SoftEng-Design lecture slides
**Total marks:** 40

> The CLOs and PO mapping below are drafted from the slide content. If your course outline has its own official CLO and PO wording, replace the text in the tables and keep the CLO numbers that match your outline.

---

## 1. Course Learning Outcomes (CLOs)

On successful completion, students will be able to:

| CLO | Outcome statement | Bloom level | Domain | Suggested PO |
|---|---|---|---|---|
| CLO1 | Explain the fundamental software design concepts (modularity, coupling, cohesion, abstraction, information hiding), architectural styles and user interface design principles. | C1 to C2 | Cognitive | PO1 (Engineering knowledge) |
| CLO2 | Apply object-oriented design metrics (CBO, WMC, RFC, LCOM) to measure the quality of a class design. | C3 | Cognitive | PO2 (Problem analysis) |
| CLO3 | Analyze and compare design patterns (GoF and enterprise application patterns) and their trade-offs. | C2 to C4 | Cognitive | PO2 (Problem analysis) |
| CLO4 | Evaluate design decisions using design principles and pattern benefits and liabilities. | C5 | Cognitive | PO3 (Design/development of solutions) |
| CLO5 | Design a software solution by selecting and applying an appropriate design pattern. | C6 | Cognitive | PO3 (Design/development of solutions) |

**Bloom's cognitive levels used:** C1 Remember, C2 Understand, C3 Apply, C4 Analyze, C5 Evaluate, C6 Create.

---

## 2. Question-CLO-Bloom Mapping

| Question | Topic (from slides) | CLO | Bloom level | Action verb | Marks |
|---|---|---|---|---|---|
| Q1 | Coupling and cohesion | CLO1 | C1 Remember | Define | 2 |
| Q2 | GoF pattern categories | CLO3 | C1 Remember | Name, list | 2 |
| Q3 | UI design principles | CLO1 | C1 Remember | List | 2 |
| Q4 | MVC architectural style | CLO1 | C2 Understand | Explain | 4 |
| Q5 | Data Mapper, Domain Model, ORM | CLO3 | C2 Understand | Explain | 4 |
| Q6 | CBO, WMC, RFC | CLO2 | C3 Apply | Calculate | 5 |
| Q7 | LCOM2, LCOM3 | CLO2 | C3 Apply | Calculate | 5 |
| Q8 | Inheritance mapping patterns | CLO3 | C4 Analyze | Compare | 4 |
| Q9 | Decorator vs subclassing | CLO3 | C4 Analyze | Analyze | 4 |
| Q10 | Singleton | CLO4 | C5 Evaluate | Evaluate, justify | 4 |
| Q11 | Strategy | CLO5 | C6 Create | Design | 4 |
| | | | | **Total** | **40** |

### Marks by CLO

| CLO | Questions | Marks | Percentage |
|---|---|---|---|
| CLO1 | Q1, Q3, Q4 | 8 | 20% |
| CLO2 | Q6, Q7 | 10 | 25% |
| CLO3 | Q2, Q5, Q8, Q9 | 14 | 35% |
| CLO4 | Q10 | 4 | 10% |
| CLO5 | Q11 | 4 | 10% |
| **Total** | | **40** | **100%** |

### Marks by Bloom level

| Level | Questions | Marks | Percentage |
|---|---|---|---|
| C1 Remember | Q1, Q2, Q3 | 6 | 15% |
| C2 Understand | Q4, Q5 | 8 | 20% |
| C3 Apply | Q6, Q7 | 10 | 25% |
| C4 Analyze | Q8, Q9 | 8 | 20% |
| C5 Evaluate | Q10 | 4 | 10% |
| C6 Create | Q11 | 4 | 10% |
| **Total** | | **40** | **100%** |

---

## 3. Questions and Answers

## Level 1: Remember (6 marks)

### Q1. (2 marks)
**CLO1 | C1 Remember | 2 marks**

Define *coupling* and *cohesion*. Which one should a good design have a low level of, and which a high level?

**Answer:**
Coupling is a measure of the interdependence among components in a program. Cohesion is a measure of the strength of association of the elements within a component. A good design has **low coupling** and **high cohesion**, so components are independent of each other and each one does one well-defined job.

### Q2. (2 marks)
**CLO3 | C1 Remember | 2 marks**

The GoF patterns fall into three categories. Name the three categories and give two example patterns for each.

**Answer:**

| Category | Example patterns |
|---|---|
| Creational | Factory Method, Singleton |
| Structural | Adapter, Facade |
| Behavioral | Strategy, Observer |

### Q3. (2 marks)
**CLO1 | C1 Remember | 2 marks**

List any four user interface design principles.

**Answer:**
1. Learnability: the software is easy to learn so users can start working quickly.
2. User familiarity: the interface uses terms and concepts from the users' own experience.
3. Consistency: comparable operations are activated in the same way.
4. Minimal surprise: the behavior of the software does not surprise users.

(Others: recoverability, user guidance, user diversity.)

---

## Level 2: Understand (8 marks)

### Q4. (4 marks)
**CLO1 | C2 Understand | 4 marks**

Explain the roles of the Model, the View and the Controller in the MVC style. Why is separating presentation from the model considered an important design principle?

**Answer:**
- **Model:** represents information about the domain.
- **View:** represents the display of the model in the user interface.
- **Controller:** takes user input, manipulates the model, and makes the view update appropriately. The UI is therefore a combination of the view and the controller.

Separating presentation from the model is one of the most important design principles in software because the model can change, grow or be tested without depending on how it is displayed, and the same model can be shown in different views. The only time it should not be followed is in very simple systems where the model has no real behavior.

### Q5. (4 marks)
**CLO3 | C2 Understand | 4 marks**

Explain what the Data Mapper pattern does. How does it relate to the Domain Model and to Object-Relational Mapping (ORM)?

**Answer:**
Data Mapper is a layer of software made of a set of mappers that moves data between in-memory objects and the database, while keeping them independent of each other and of the mapper itself. The in-memory objects do not even need to know that a database exists. It is also known as Repository or Data Access Object (DAO).

It fits well with the **Domain Model**, because the domain objects hold both behavior and data and should stay free of database code. **ORM** is the general idea of mapping objects to relations: one table per class in the domain layer, and each object stored as a table row. Data Mapper is one way to implement that mapping.

---

## Level 3: Apply (10 marks)

### Q6. (5 marks)
**CLO2 | C3 Apply | 5 marks**

Consider this class:

```java
class Controller {
    private boolean alarm;
    private Bell b;
    private Light l;

    public Controller(Bell ab, Light al) { alarm = false; b = ab; l = al; }
    public void alarmSignal() { alarm = true; }
    public void cancelAlarm() { alarm = false; System.out.println("False alarm !!"); }
    public void confirmAlarm() {
        if (alarm == true) {
            if (b != null) b.ring();
            if (l != null) l.open();
            alarm = false;
        } else
            System.out.println("False alarm !!");
    }
    public void stopAlarm() {
        if (b != null) b.stop();
        if (l != null) l.close();
    }
}
```
Calculate: (a) CBO (1 mark), (b) WMC using McCabe complexity (2 marks), (c) RFC (2 marks).

**Answer:**

**(a) CBO** is the number of classes used by the class. `Controller` uses `Bell` and `Light`, so **CBO = 2**.

**(b) WMC (McCabe)** is the sum of the complexities of all methods, where each method's complexity is the number of conditions + 1.

| Method | Conditions | Complexity |
|---|---|---|
| Constructor | 0 | 1 |
| `alarmSignal()` | 0 | 1 |
| `cancelAlarm()` | 0 | 1 |
| `confirmAlarm()` | 3 (`if alarm`, `if b`, `if l`) | 4 |
| `stopAlarm()` | 2 (`if b`, `if l`) | 3 |

**WMC = 1 + 1 + 1 + 4 + 3 = 10**

**(c) RFC = M + R**
- M = number of class methods = 5 (constructor, `alarmSignal`, `cancelAlarm`, `confirmAlarm`, `stopAlarm`)
- R = number of different methods called by them = 4 (`ring`, `open`, `stop`, `close`)

**RFC = 5 + 4 = 9**

### Q7. (5 marks)
**CLO2 | C3 Apply | 5 marks**

Consider this class:

```java
class Circle {
    private double cx, cy, radius;
    public Circle(double x, double y, double r) { cx = x; cy = y; radius = r; }
    public double area() { return 3.14 * radius * radius; }
    public void move(double dx, double dy) { cx += dx; cy += dy; }
}
```
Calculate LCOM2 (2.5 marks) and LCOM3 (2.5 marks). Show your values for m, a and each ma_i, and say what the results mean for cohesion.

**Answer:**

Formulas: LCOM2 = 1 − Σ(ma_i)/(m·a) and LCOM3 = (m − Σ(ma_i)/a) / (m − 1), where m is the number of methods, a the number of attributes, and ma_i the number of methods that use attribute i.

- m = 3 (constructor, `area`, `move`)
- a = 3 (`cx`, `cy`, `radius`)
- ma_cx = 2 (constructor, `move`)
- ma_cy = 2 (constructor, `move`)
- ma_radius = 2 (constructor, `area`)
- Σ(ma_i) = 6

**LCOM2** = 1 − 6/(3 × 3) = 1 − 0.667 = **0.33**

**LCOM3** = (3 − 6/3) / (3 − 1) = (3 − 2) / 2 = **0.5**

**Meaning:** for both metrics a smaller value is better. A value of 0 means perfect cohesion, and an LCOM3 value above 1 would mean there are dead attributes. Here both values are between 0 and 1, so the class has moderate cohesion. The `area` method only touches `radius`, and `move` only touches the position, which lowers cohesion a little.

---

## Level 4: Analyze (8 marks)

### Q8. (4 marks)
**CLO3 | C4 Analyze | 4 marks**

Compare Single Table, Class Table and Concrete Table Inheritance. For each, give one advantage and one disadvantage, and state which one needs joins when loading an object.

**Answer:**

| Pattern | Idea | Advantage | Disadvantage |
|---|---|---|---|
| Single Table Inheritance | One table with columns for all fields of all classes | No joins when retrieving data; refactoring fields up or down the hierarchy does not change the DB | Some columns are only used by some subclasses, which wastes space and can be confusing; the table may become too large |
| Class Table Inheritance | One table per class, linked by foreign keys | All columns are relevant for every row, so tables are easy to understand and waste no space | Loading an object needs a join or multiple queries; moving fields in the hierarchy changes the DB |
| Concrete Table Inheritance | One table per leaf class, with all its fields | Each table is self-contained with no irrelevant fields; no joins when reading | Data redundancy; if a superclass field changes, every table must be changed |

**Class Table Inheritance** is the one that needs joins (or multiple queries) to load an object, because the data of one object is spread across several tables.

### Q9. (4 marks)
**CLO3 | C4 Analyze | 4 marks**

A graphics editor needs text views that can have any combination of a border, a scroll bar and a shadow. Analyze why using subclassing leads to a "class explosion", and how the Decorator pattern avoids it. State one liability of Decorator.

**Answer:**
Inheritance is static: the features are fixed when the object is created and cannot be added or removed afterwards. To support every combination of border, scroll bar and shadow, a new subclass is needed for each combination (`BorderedText`, `ScrollableText`, `BorderedScrollableText`, ...). The number of classes grows quickly with every new feature.

With the **Decorator** pattern, each feature is a separate decorator class (`BorderDecorator`, `ScrollDecorator`, `ShadowDecorator`) that has the same interface as the component and holds a reference to a component. A text view is simply wrapped inside the decorators needed, in any combination, and responsibilities can be added or removed at runtime. This avoids both the explosion of subclasses and large feature-laden classes high up in the hierarchy.

**Liability:** it produces lots of small objects, which can be hard to learn and debug.

---

## Level 5: Evaluate (4 marks)

### Q10. (4 marks)
**CLO4 | C5 Evaluate | 4 marks**

A teammate wants to make the database access class a Singleton "because we only need one connection". Evaluate this decision using the benefits and liabilities of Singleton. Would you accept it? Justify your answer.

**Answer:**
**Benefits of Singleton:** it guarantees that a class has only one object and provides a global access point to it. For a single database connection, this matches the teammate's goal.

**Liabilities:**
- It mixes object management (keeping track of the sole instance) with object behavior in one class.
- A global unique object makes debugging and unit testing difficult, because singleton objects cannot be easily mocked.

**Judgement:** I would **not accept it as proposed**. The need for "one connection" does not require a globally accessible class. If the database class is a Singleton, every class that uses it depends on that global object, which increases coupling and makes unit tests hard because a fake database cannot be substituted. A better design is to create one instance and pass it to the classes that need it (for example through a Data Mapper/Repository interface). That still gives a single connection, but it stays easy to test. The Singleton would only be acceptable if the project is very small and testing is not a concern.

---

## Level 6: Create (4 marks)

### Q11. (4 marks)
**CLO5 | C6 Create | 4 marks**

A navigation app must calculate routes for walking, car and public transport, and the user must be able to switch the mode at runtime. Design a solution using the Strategy pattern. Give the class diagram (or a Java skeleton) showing the Context, the Strategy interface and at least three concrete strategies. Explain how a new mode (e.g. cycling) can be added without changing the Context.

**Answer:**

**Class structure**

```
        +--------------+        uses        +-------------------+
        |  Navigator   |------------------->|  <<interface>>    |
        |  (Context)   |                    |  RouteStrategy    |
        +--------------+                    +-------------------+
        | setStrategy()|                    | buildRoute(a, b)  |
        | route(a, b)  |                    +-------------------+
        +--------------+                       ^      ^      ^
                                               |      |      |
                                    WalkingStrategy  CarStrategy  PublicTransportStrategy
```

**Java skeleton**

```java
// Strategy: common interface for all route algorithms
interface RouteStrategy {
    String buildRoute(String from, String to);
}

// Concrete strategies
class WalkingStrategy implements RouteStrategy {
    public String buildRoute(String from, String to) {
        return "Walking route from " + from + " to " + to;
    }
}

class CarStrategy implements RouteStrategy {
    public String buildRoute(String from, String to) {
        return "Car route from " + from + " to " + to;
    }
}

class PublicTransportStrategy implements RouteStrategy {
    public String buildRoute(String from, String to) {
        return "Public transport route from " + from + " to " + to;
    }
}

// Context: holds a strategy and uses only the interface
class Navigator {
    private RouteStrategy strategy;

    public void setStrategy(RouteStrategy strategy) {
        this.strategy = strategy;          // can be changed at runtime
    }

    public String route(String from, String to) {
        return strategy.buildRoute(from, to);
    }
}

// Usage
class Main {
    public static void main(String[] args) {
        Navigator nav = new Navigator();
        nav.setStrategy(new WalkingStrategy());
        System.out.println(nav.route("Home", "Campus"));
        nav.setStrategy(new CarStrategy());        // switch mode at runtime
        System.out.println(nav.route("Home", "Campus"));
    }
}
```

**Adding a new mode (cycling)**

Create a new class `CyclingStrategy implements RouteStrategy` and pass it to `setStrategy(...)`. The `Navigator` class does not change, because it only knows the `RouteStrategy` interface. This is the main benefit of Strategy: new algorithms can be added without changing the Context, complex `if/else` conditionals for choosing the mode are avoided, and the algorithm can be swapped at runtime. A liability is that the number of objects in the application increases.
