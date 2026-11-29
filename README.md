# Software Design — Examination Answer Sheet

# UML Structural Diagrams link:https://rashsed60cyber.github.io/it24014-uml-studio/
**Course:** Software Engineering | **Module:** Software Design (Ref: `4-SoftEng-Design`)
**Qualification Level:** Bachelor (BNQF Level 6) | **Full Marks:** 40 | **Duration:** 60 Minutes

---

## Section I — Foundational Recall (C1) [10 Marks]

### Question 1 [2 marks each]

**(a) Primary input to the software design process / what detailed design specifies**
The primary input to the software design process is the **requirements specification** (functional and non-functional requirements produced during analysis). Detailed design specifies the **desired internal behavior of individual components** — i.e., the algorithms, data structures, interfaces, and logic needed to implement each module.

**(b) Coupling Between Object classes (CBO)**
CBO is a design quality metric that counts **the number of other classes a given class is coupled to** (through method calls, attribute references, inheritance, etc.). **Inheritance links are normally excluded** from this count, since CBO focuses on non-inheritance (association/dependency) coupling.

**(c) Two architectural styles besides Layered and Pipes and Filters**
Any two of the following:
- **Event-Based** architecture
- **MVC (Model-View-Controller)**
- **Blackboard/Repository** architecture

**(d) Intent of the Facade pattern**
The Facade pattern's intent is to **provide a unified, higher-level interface to a set of interfaces in a subsystem**, making the subsystem easier to use for client code.

**(e) Purpose of Foreign Key Mapping**
Foreign Key Mapping is used to **map an association/reference between objects to a foreign key reference between the corresponding database tables**, preserving object relationships in a relational schema.

---

## Section II — Design Reasoning & Analysis (C2) [30 Marks]

### Question 2 [5 marks — CO1]
**Why are software systems decomposed into smaller components, and how do low coupling and high cohesion support maintainable design?**

Software systems are decomposed into smaller components with explicit interfaces because large, monolithic systems are difficult to understand, test, and modify as a whole. Decomposition breaks a complex system into **named components with well-defined interfaces and separated responsibilities**, making each piece easier to reason about independently.

- **Low coupling** reduces the interdependence between components, so a change in one component is less likely to ripple into others — this makes the system easier to modify and reduces the risk of introducing defects elsewhere.
- **High cohesion** means the elements within a single component are strongly related and focused on one responsibility, which improves clarity, reusability, and makes each component easier to understand, test, and maintain.

Together, low coupling and high cohesion produce a design where components can be developed, tested, and changed in isolation — directly supporting maintainability.

### Question 3 [6 marks — CO2]
A class has *m* = 3 methods and *a* = 4 attributes, with attribute usage counts across methods summing to Σᵢ₌₁ᵃ ma(i) = 10.

**(a) Compute LCOM2 and explain what a lower value signifies [3 marks]**

The LCOM2 formula is:

```
LCOM2 = 1 - (Σ ma(i)) / (m × a)
LCOM2 = 1 - (10) / (3 × 4)
LCOM2 = 1 - 10/12
LCOM2 = 1 - 0.833
LCOM2 ≈ 0.167
```

A **lower LCOM2 value signifies higher cohesion** — the class's methods share more attributes in common, meaning the class is more functionally focused and better designed (a value close to 0 is desirable; a value close to 1 indicates the class may be doing unrelated things and could be a candidate for splitting).

**(b) WMC (Weighted Methods per Class) [3 marks]**

WMC is defined as:

```
WMC(A) = Σᵢ₌₁ᴺ Cᵢ
```

i.e., the **sum of the complexities of all methods** defined in a class. Two ways method complexity can be quantified:
1. **Lines of Code (LOC)** per method.
2. **McCabe's Cyclomatic Complexity** (number of independent paths through the method, conditions + 1).

### Question 4 [5 marks — CO3]
**Contrast the Layered architectural style with the Event-Based architectural style**

| Aspect | Layered | Event-Based |
|---|---|---|
| Organization | Components are organized into **hierarchical layers**, where each layer depends only on the layer directly beneath it | Components are organized as **producers and consumers** connected through an event distribution mechanism |
| Communication | Communication occurs through **direct calls from a layer to the layer below it** (strict, uniform layer-to-layer interaction) | Communication occurs via **events** — producers emit/announce events, and consumers **register for and receive** events they are interested in, without direct knowledge of each other |
| Coupling style | Layers are coupled in a fixed vertical order | Components are loosely coupled and interact indirectly through the event bus/dispatcher |

### Question 5 [7 marks — CO4]
**Composite Pattern**

**(a) Intent and why maximizing/unifying the component interface helps client code [3 marks]**
The intent of the Composite pattern is to **compose objects into part-whole (tree) hierarchies**, allowing individual objects and compositions of objects to be treated **uniformly**. By maximizing/unifying the interface across both leaf and composite objects, client code does not need to distinguish between a single object and a group of objects — it can treat them identically, simplifying client logic.

**(b) Main structural participants [2 marks]**
- **Component** — the common interface for both leaf and composite objects
- **Leaf** — a primitive object with no children
- **Composite** — an object that holds child components (which may themselves be leaves or composites)
- **Client** — interacts with objects through the Component interface

**(c) One benefit and one liability [2 marks]**
- **Benefit:** Makes client code simpler, since clients treat leaf and composite objects uniformly without special-casing.
- **Liability:** Can make the design **overly general**, making it harder to restrict which components can legally contain which types of children.

### Question 6 [7 marks — CO4]
**Adapter Pattern**

**(a) Intent and Object Adapter vs. Class Adapter [4 marks]**
The intent of the Adapter pattern is to **convert the interface of an existing class into another interface clients expect**, allowing classes with incompatible interfaces to interoperate.

- **Object Adapter:** Uses **composition** — the adapter holds an instance of the Adaptee and **delegates** calls to it (e.g., `adaptee.specificRequest()`).
- **Class Adapter:** Uses **inheritance** — the adapter class **extends** the Adaptee and overrides/adds methods directly (e.g., `extends ... super.specificRequest()`).

**(b) One benefit and one liability [3 marks]**
- **Benefit:** New adaptee classes can be integrated **without modifying existing code**, promoting reuse of incompatible interfaces.
- **Liability:** Introduces **extra indirection and complexity**, which can make the design harder to follow and reason about compared to a direct interface.

### Question 7 [10 marks — CO5]

**(a) How Data Mapper separates in-memory domain objects from database persistence, and how it pairs with a Domain Model [4 marks]**
The **Data Mapper** pattern transfers data between in-memory domain objects and the database **while keeping them isolated from one another** — domain objects have no knowledge of the database schema or persistence logic. It pairs with a **Domain Model** by allowing the domain objects to focus purely on business logic and behavior, while the mapper handles all the reading/writing to the database, keeping persistence concerns completely separate from domain logic.

**(b) Single Table Inheritance vs. Class Table Inheritance [6 marks]**

| Aspect | Single Table Inheritance | Class Table Inheritance |
|---|---|---|
| Structure | **One table** holds fields for an entire class hierarchy | **One table per class** in the hierarchy, linked by foreign keys |
| Advantage | No schema change needed when pushing fields up/down the hierarchy | Includes only relevant columns per row — no wasted space, and clear alignment with the domain model |
| Limitation | Includes irrelevant columns, wasted space, and large tables | Requires **joins/multiple queries**, and schema changes are needed when refactoring fields up/down the hierarchy |

---

## D. Outcome Mapping, Taxonomy & Pacing Summary

| Item | CO1 | CO2 | CO3 | CO4 | CO5 | Bloom | Marks | Suggested Time |
|---|---|---|---|---|---|---|---|---|
| Q1(a) | ✔ | | | | | C1 | 2 | 2 min |
| Q1(b) | | ✔ | | | | C1 | 2 | 2 min |
| Q1(c) | | | ✔ | | | C1 | 2 | 1 min |
| Q1(d) | | | | ✔ | | C1 | 2 | 1 min |
| Q1(e) | | | | | ✔ | C1 | 2 | 2 min |
| Q2 | ✔ | | | | | C2 | 5 | 7 min |
| Q3 | | ✔ | | | | C2 | 6 | 9 min |
| Q4 | | | ✔ | | | C2 | 5 | 7 min |
| Q5 | | | | ✔ | | C2 | 7 | 10 min |
| Q6 | | | | ✔ | | C2 | 7 | 9 min |
| Q7 | | | | | ✔ | C2 | 10 | 10 min |
| **Total** | **7** | **8** | **7** | **16** | **12** | C1: 10 (25%) / C2: 30 (75%) | **40** | **60 min** |

---

*Prepared as a complete model answer key for the OBE-based Software Design examination paper (Ref: `4-SoftEng-Design`).*
