## Dimension Cards
* Simple
  * KISS: Keep It Simple Stupid
    * Simple means readable and maintainable. Overengineering is harmful.
    * Avoid inheritance, low-level optimization, complex algorithms, fancy language features, configurability, ...
    * Links: 
  * MIMC: More Is More Complex
    * Complexity is bad, complexity concentrated in one spot is worse
    * Avoid having many classes/methods/parameters/dependencies as well as large classes/methods, ...
    * Links: 
  * YAGNI: You ain't gonna need it
    * It's a waste of time and you even have to maintain it
    * Avoid implementing unrequested features, unused configurability, ...
    * Links:
  * RoE: Rule of Explicitness
    * Explicit solutions are less error-prone and easier to understand and debug
    * Avoid configurability, indirection (events, listeners, observers, etc.)
    * Links:
  * PLS: Principle of Least Surprise
    * "Clever" solutions which are surprising are harder to understand, harder to debug and contain contain more bugs.
    * Avoid complex language features, strive for readability instead of brevity
    * Links:
* Powerful
  * GP: Generalization Principle
    * Foresighted, Generic solutions are reusable and future requirements will also be addressed
    * Use abstractions, configurability, indirection, GoF patterns, polymorphism, ...
    * Links: 
  * FP: Flexibility Principle
    * Flexible solutions can be changed in the future more easily
    * Use configurability, have stable APIs, decouple from other services, ...
    * Links:
  * NFR: Non-Functional Requirments
    * Performance, scalability, portability, etc. have to be considered before and during implementation.
    * 
    * Links
  * ?
* Abstract
  * MP: Model Principle
    * The structure of the solution should be similar to the structure of the problem. This makes the code easier to understand.
    * Put code where it belongs naturally. Have classes like `Library` instead of `BookManager`. 
    * Links:
  * Architectural Constraints
    * Establish architectural constraints, obey and check them
    * Avoid circular dependencies, don't bypass a layer, Don't use hacks like reflection to circumvent visibility modifiers and constraint checking
    * Links:
  * LC: Low Coupling
    * Tight coupling creates ripple-effects and makes the code less maintainable.
    * Use additional layer, indirection, observers, messaging, etc. and avoid assumptions about other parts of the software.
    * Links:
  * HC: High Cohesion
    * Low cohesion means unrelated functionality can interfere with each other.
    * Have separate methods/classes/packages/artifacts/systems for separate functionality.
    * Links:
* Concrete
  * DRY: Don't Repeat Yourself
    * Avoid duplication
    * Extract method, extract class, polymorphism, template method, strategy pattern, ...
    * Links: 
  * ECV: Encapsulate the Concept that Varies
    * If you see variation, extract it into a more generic class
    * Let code grow naturally, use refactorings like extract method, use GoF patterns,, ...
    * Links: 
  * TdA: Tell, don't Ask
    * Pushing computations down to the classes which have the data distributes functionality and reduces complexity in those classes which are already large.
    * Avoid plain Getters and Setters. Instead of `person.getDateOfBirth()` and computing an age, have `person.getAge()`.
    * Links: 
  * Let it Grow
    * Letting code grow naturally while it is continuously refactored often results in better designs than big upfront designs.
    * Let code grow further if there is no clear way to refactor, refactor those parts that are untidy
    * Links:
* Idealistic
  * UP: Uniformity Principle
    * Solve similar problems in the same way. This is more understandable and maintainable.
    * Have a consistent structure, a consistent naming scheme and use the same mechanisms and libraries everywhere
    * Links:
  * Bad quality kills us in the long run
    * It may be faster now but we need to be fast tomorrow, too.
    * Refactor continuously, adhere to the architecture, don't be lazy
    * Links
  * A penny saved is a penny got
    * It might not be the biggest advantage, but it's not a big cost either. Making little improvements a habit sums up to a big advantage.
    * Assign meaningful identifiers even to local variables, refactor continuously, apply boyscout rule
    * Links:
  * Don't misuse
    * Using APIs in odd ways can be fragile and hard to understand
    * Adhere to conventions of frameworks, don't depend on undocumented behavior
    * Links
  * No shortcuts
    * A workaround typically means, there is a better solution
    * Don't ignore warning, don't implement workarounds, don't deactivate checks
    * Links
* Pragmatic
  * Time to Market
    * Going online soon, means to have value soon. We can refactor later.
    * Release early release often, "known bugs". Below the line a certain degree of technical debt is cheaper.
    * Links:
  * Customer Focus
    * This is not what the customer pays us for!
    * Don't implement something that is not requested.
    * Links:
  * In the Concrete Case
    * Your arguments are valid but in the concrete case the advantages won't be important
    *
    * Links:
  * ?
* Technologic
  * Don't invent the wheel twice
    * If it's already solved, it's probably solved in a better way than we will manage to do in the time we have
    * Use established libraries, frameworks; have a look at research papers
    * Links: KISS, GP
  * If it hurts, do it more often.
    * Typically it's easier and less effort to go small steps continuously than to wait until there is a huge gap to bridge. The pain will be bigger if we wait
    * Update dependencies regularly, refactor continuously, merge often, release early, release often
    * Links:  
  * We will never know if we don't try
    * Sometimes you have to experiment to find something out. Later we can refactor in the one or the other way.
    * Try new frameworks and libraries, new coding guidelines, new architecture styles, etc.
    * Links:
  * Don't get left behind
    * If there is a huge gap between the technology level of the code and the level of the environment, maintainability suffers.
    * Old versions not for download, old docs harder to find, new people don't know this anymore, bugs are already fixed, ...
    * Links
* Robust
  * Experience and Knowledge
    * If we use the technology, we have the most experience with, we will be faster and have fewer bugs.
    * Stick to old but known technology, don't experiment
    * Links:
  * Risk
    * Experimenting can be risky
    * Unstable software, more bugs, unknown problems
    * Links:
  * ML: Murphy's Law
    * Avoid possibilities for something to go wrong or to get misused
    * Use defensive programming, final, immutability, a common naming scheme, avoid duplication and complexity
    * Links: MP
  * Standards
    * Sticking to standards makes systems easier to understand and reduces bugs
    * Use standard technologies, standard architectures, standard coding styles, standard formatting, standardized checklists, etc.
    * Links

Missing:
* IH/E => Powerful?
* EUHM
* IAP
* PSU

## Other Cards
* Action
  * Need a Break
    * I cannot concentrate anymore.
  * Second Opinion 
    * We cannot agree. Let's get some help.
  * Team decision
    * The decision is too important to take alone. Let's have the whole team decide.
  * Flip a Coin
    * The difference between the competing solutions is not worth the discussion. Let's flip a coin.
  * Client Decides
    * The client who calls the API knows best how the ideal API should look like.
  * Product Owner Decides
    * This has a significant impact on functionality. The product owner should at least be involved in the decision.
  * Missing Information
    * Do we have enough information to make the decision? Maybe we should first gather more information
  * Defer Decision
    * Do we need to make this decision now? Let's defer the decision. Our future selves will know more.
  * Research
    * Has somebody already solved the problem? Maybe there is a pattern? Let's do some research
  * Divide and Conquer
    * Actually we are mixing up two aspects or two decisions here. Let's discuss them separately.
* Questions
  * What's the best solution for the client?
  * How important is the decision?
  * Is there a third solution?
  * What will happen if we make the wrong decision?
  * What will happen if we don't decide right now?

## Scenarios to test against
* Microservice vs. monolith?
* Abstract from framework/API by using an additional abstraction layer