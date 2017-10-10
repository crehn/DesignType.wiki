## Dimension Cards

Common comments:
* MW: would prefer a bit more concrete arguments. Only having the definition of principles is often too abstract. The "why" must not be missing.
* MW: could not remember all changes we discussed like some moves of principles from abstract to somewhere? Can you?

* Simple
  * KISS: Keep It Simple Stupid
    * CR: Simple means readable, maintainable and less error-prone. Overengineering is harmful.
    * ~~MW: Keeping the code as simple as possible makes it easy to read and easy to understand.~~
    * Concrete MW: Think about code you will have to maintain. Everything that is complex, obscure and ambiguous will lead you to frustration and hence to more bugs. ~~Though it may take time making it simple isn't it worthwhile?~~ Striving for simplicity means to avoid inheritance, low-level optimization, complex algorithms, fancy (language) features, configurability.
    * Long CR: Complex code typically contains more bugs and it has to be maintained (maybe even by other people). To others it may seem obscure which can lead to frustration and bad code quality. So better avoid inheritance, low-level optimization, complex algorithms, fancy (language) features, configurability, etc.
    * Links: 
    * Complementary arguments: UP
    * Comments/Discuss: 
      * CR: Read and understand is effectively the same argument. Maintainable and less error-prone is missing. Shorter sentences are easier/faster to read. Furthermore dropping the term "overengineering" might be helpful to those who cannot remember it as this term is frequently used in discussions. It's often easier to point out the downsides of the other solution.
      * MW: let us take your abstract. I added the concrete one. 
      * CR: Sorry, but your first sentence is barely understandable. I don't know what you are trying to say so correcting grammar is difficult for me. The time-saving aspect is pragmatic, not simple. In fact: sometimes simple solutions are harder and take more time to some up with. 
      * MW: ok got me - better this way?
      * Better. Please also have a look at my new version. I tried to use your ideas and put them into a nicer form.
  * MIMC: More Is More Complex
    * CR: Everything that's "more", creates more complexity and complexity means bad maintainability.
    * MW: Simplicity allows to comprehend more. Complexity reduces it and costs more time to follow.
    * Examples: Avoid having many classes/methods/parameters/dependencies as well as large classes/methods, ...
    * Links: 
    * Comments/Discuss: 
      * MW: yours is only a statement but no argument. Cause is missing.
      * CR: You solution describes rather KISS than MIMC. To be honest, that's the problem with mine, too. I've tried to improve that.
  * ~~YAGNI: You ain't gonna need it~~
    * CR: It's a waste of time and you even have to maintain it
    * Examples: Avoid implementing unrequested features, unused configurability, ...
    * Links:
    * Comments/Discuss: 
      * MW: I don't see it here. It is covered for simple by KISS and MIMC. See it at pragmatic.
      * CR: In my eyes, it's better here, because it refers to the fact that it has to be maintained. But as long as we have it, it's OK. I'll copy it.
  * RoE: Rule of Explicitness
    * CR: Explicit solutions are less error-prone and easier to understand and debug.
    * Examples: Avoid configurability, indirection (events, listeners, observers, etc.)
    * Links:
    * Comments/Discuss: 
      * MW: hmm, are also faster to write, so could be also pragmatic...
      * Faster to write (time to market) is the pragatic argument; explict is the simple argument
  * PLS: Principle of Least Surprise
    * CR: In interface design, always do the least surprising thing. Surprises create bugs.
    * MW: Fancy features often come with bad surprises like being harder to understand/debug or bugs.
    * Examples: Avoid complex language features, strive for readability instead of brevity
    * Links:
    * Comments/Discuss:
      * CR: Again we both mixed a principle up with KISS. Here is another try.
* Powerful
  * GP: Generalization Principle
    * CR: Foresighted, generic solutions are reusable and future requirements will be addressed, too.
    * ~~MW: Generalizing the concrete allows to reuse functionality and solves more than only one problem~~
    * Concrete MW: Foresighted solutions reduce the necessity of refactoring and are more stable over time. Generic solutions often need less code and additionally offer extensibility by design. So better use abstractions, configurability, indirection, GoF patterns, polymorphism etc.
    * ~~Examples: Use abstractions, configurability, indirection, GoF patterns, polymorphism, ...~~
    * ~~Examples MW: Collections, Logging APIs, etc.~~
    * Links: 
    * Comments/Discuss: 
      * MW: main argument should be reusability only, extensibility or flexibility is a separate one
      * CR: No. I don't like GP to be degraded. But I see that the difference between GP and Extensibility is minor. Other idea: let's have reusability as a separate card. I typically don't like it as an argument (as I'm simple) but it's frequently used.
      * MW: think we should sharpen the difference to the other principles...
      * CR: I'm not sure about "sharpening the difference". Depends on what you mean by that. Concerning the "concrete MW": is completely lacks examples. That's not helpful.
      * MW: changed it but the why is more important for me here than the exampels, maybe those can be put into the wiki as explanation.
      * CR: I'd like to have the examples here. But I really like your explanation. I've improved expression a bit. otherwise I think that's already good.
  * FP: Flexibility Principle
    * CR: Flexible solutions can be changed in the future more easily
    * MW: For a next version in future potential impediments should be considered now and not then
    * Examples: Use configurability, have stable APIs, decouple from other services, ...
    * Links:
    * Comments/Discuss: 
      * MW: yours is a bit abstract. I would prefer something more concrete.
      * CR: Your sentence is barely understandable. At least I am not sure whether I understand it correctly...
  * NFR: Non-Functional Requirments
    * CR: Performance, scalability, portability, etc. have to be considered before and during implementation.
    * MW: Scalability, Security, Performance, Reliability and the like are important aspects of a design upfront.
    * Links
    * Comments/Discuss: 
      * CR: no improvement in my eyes. Furthermore I don't like the "upfront" which sounds like this principle is irrelevant during implementation.
  * ~~Extensibility~~
    * MW: Extensions/Configurations should be addable easily and without necessity to change existing code.
    * Examples: Template Method, Strategy pattern, Chain of responsibility, Decorator, etc.
    * Links
    * Comments/Discuss: 
      * CR: See GP
  * Reusability Principle
    * A reusable solution saves time in the future.
    * Examples: Extract a separate function, class, library, service; develop a framework
    * Links:
* Abstract
  * MP: Model Principle
    * CR: The structure of the solution should be similar to the structure of the problem. This makes the code easier to understand.
    * MW: The structure of the solution should be similar to the structure of the problem. This reduces synthetic and hard to understand entities.
    * Examples: Put code where it belongs naturally. Have classes like `Library` instead of `BookManager`. 
    * Links:
    * Comments/Discuss: 
      * CR: I like simplicity in explanations. What's so bad with "makes the coed easier to understand"?
  * Architectural Constraints
    * CR: Establish architectural constraints, obey and check them. A strict structure keeps the code maintainable and avoids bugs.
    * MW: Architectural constraints help to avoid misusage of code because this can lead to very bad side effects.
    * Examples: Avoid circular dependencies, don't bypass a layer, Don't use hacks like reflection to circumvent visibility modifiers and constraint checking
    * Links:
    * Comments/Discuss:
      * CR: It's not about misuse. It's about structure.
  * LC: Low Coupling
    * CR: Tight coupling creates ripple-effects and makes the code less maintainable.
    * Concrete MW: Decoupling frees oneself from internal knowledge about other modules, makes much more independent from other ones changes and supports a better and easier reuse of modules. ~~This maybe means working more with abstractions but exactly this eases maintainability.~~ Additional layers, indirection, dependency injection, observers, messaging, etc help to decouple.
    * Long CR: If you decouple, you don't need to know internal details about other parts of the system. Furthermore it makes you independent from changes in those other parts and maybe even supports reuse. So better use additional layers, indirection, dependency injection, observers, messaging, etc.
    * Links:
    * Comments/Discuss: 
      * MW: like it. Would add: maintainable and reusable.
      * CR: It already says maintainable. Reuse is typically a fake argument and those who like it can have their own card (RP, see above)
      * MW: did the concrete one
      * CR: It's not concrete enough. If you want to provide something helpful beyond examples of how to decouple, we could explain why decoupling improves maintainability. You started doing so by mentioning that LC makes you independent from changes (i.e. it reduces ripple-effects). 
      * MW: tried more why...
      * CR: Expressed more nicely
  * HC: High Cohesion
    * CR: Low cohesion means unrelated functionality can interfere with each other.
    * MW: Everything that is related should be kept together so it can be found more easily and unrelated functionality does not interfere with other code.
    * Examples: Have separate methods/classes/packages/artifacts/systems for separate functionality.
    * Links:
    * Comments/Discuss:
      * CR: HC to the extreme (having everything separate) does not help to find code better. HC often comes with finding coe better. But thats because HC often comes with MP.
* Concrete
  * DRY: Don't Repeat Yourself
    * CR: Duplications makes changing the code cumbersome and leads to bugs.
    * ~~MW: There is no need to have the same functionality twice. Reusability means to extract it and use it multiple times instead of spreading (eventually buggy) code.~~
    * Concrete MW: Having a functionality more than once means to update or bugfix it at every occurrence which is more error-prone and more effort. Refactorings like method or class extraction may help as well as inheritance, polymorphism and some design patterns.
    * Examples: Extract method, extract class, polymorphism, template method, strategy pattern, ...
    * Examples MW: Build helper classes; Avoid multiple problems by one bug
    * Links: 
    * Comments/Discuss: 
      * MW: like your examples more but my last one as a hint too.
      * CR: Helper classes are bad design, a workaround you use when you can find no better solution. We should not advertise that. I've also improved my description and included your hint.
      * MW: added my concrete one
      * CR: OK. It's a bit wordy but it's definitely new and helpful information.
  * ECV: Encapsulate the Concept that Varies
    * CR: Encapsulating the varying parts helps building stable structures that are not overengineered.
    * MW: Encapsulating the varying parts helps building stable parts that are not effected by ripple effects due to changes.
    * Examples: Let code grow naturally, use refactorings like extract method, use GoF patterns, abstract classes, polymorphism ...
    * Examples MW: Use abstract classes or interfaces or the like to encapsulate
    * Links: 
    * Comments/Discuss:
      * CR: I like your description, so I copied and enhanced it.
  * TdA: Tell, don't Ask
    * CR: Instead of asking a module for information, changing it, and putting it back afterwards, better just  delegate. This reduces complexity in those classes which are already large.
    * MW: Instead of asking a module for information and storing the changes afterwards, delegation of work to the module which has all the information and can work independently puts functionality where it is located best.
    * Examples: Avoid plain Getters and Setters. Instead of `person.getDateOfBirth()` and computing an age, have `person.getAge()`.
    * Links: 
    * Comments/Discuss:
      * CR: I like your discription better than mine, so I copied and simplified it.
  * ~~Let it Grow~~ / Evolutionary Design
    * CR: Letting code grow naturally while it is continuously refactored often results in better designs than big upfront designs.
    * MW: Design often grows over time when things get more defined. The best time talking about design is maybe not now ~~but should kept in mind~~.
    * Examples: Let code grow further if there is no clear way to refactor, refactor those parts that are untidy
    * Links:
    * Comments/Discuss:
      * MW: like your definition more but my title ;)
      * CR Deal!
* Idealistic
  * UP: Uniformity Principle
    * CR: Solve similar problems in the same way. This is more understandable and maintainable.
    * Examples: Have a consistent structure, a consistent naming scheme and use the same mechanisms and libraries everywhere
    * Links:
    * Comments/Discuss: 
      * MW: would add: same way and use recognizable structures
      * CR: I don't understand what you are trying to say
  * Bad quality kills us in the long run
    * CR: It may be faster now but we need to be fast tomorrow, too.
    * Concrete MW: Bad quality frustrates maintainers, increases bug handling time, needs huge effort for changes and often starts while being careless once. Don't let it begin by using metrics, adhering to the architecture, applying code reviews and continuous refactoring.
    * Long CR: Bad quality frustrates maintainers, makes fixing bugs harder and leads to huge efforts for changes. This often starts by being careless once. Don't let a vicious circle begin. Use metrics, adhere to the architecture, apply code reviews and continuous refactoring. Don't be lazy.
    * Links
    * Comments/Discuss: 
      * MW: yours is too abstract for me.
      * CR: But mine contains the one argument that is not obvious. Everybody would think of bugs. No need for that to be stated again. But as a idealistic person who likes to point this out, you often need to convince a pragmatist. My definition helps here. 
      * MW: ok rewrote mine as concrete one
      * CR: I don't know if there is enough space on the card to explain the broken window theory, etc. Your statements may be understandable for you and me but I guess not for others. I've tried to incorporate your ideas into my examples. BTW: you cannot adhere to metrics. You can only check them. You cannot adhere to your body weight either.
      * CR: Put more nicely.
  * A penny saved is a penny got
    * CR: It might not be the biggest advantage, but it's not a big cost either. Making little improvements a habit sums up to a big advantage.
    * Assign meaningful identifiers even to local variables, refactor continuously, apply boyscout rule
    * Links:
    * Comments/Discuss: MW: great
  * ~~Don't misuse~~
    * Using APIs in odd ways can be fragile and hard to understand
    * Adhere to conventions of frameworks, don't depend on undocumented behavior
    * Links
    * Comments/Discuss: 
      * MW: not sure here "Don't misuse" and "No shortcuts" are very close to each other and specialities of "Bad quality kills us in the long run". Could we merge them anyhow?
      * CR: OK. I've merged this into "no shortcuts."
  * No shortcuts
    * A workaround typically means, there is a better solution
    * Don't ignore warning, don't implement workarounds, don't deactivate checks, adhere to conventions of frameworks, don't depend on undocumented behavior
    * Links
    * Comments/Discuss: 
      * MW: not sure here "Don't misuse" and "No shortcuts" are very close to each other and specialities of "Bad quality kills us in the long run". Could we merge them anyhow?
      * CR: merged.
* Pragmatic
  * Time to Market
    * CR: Going online soon, means to have value soon. We can refactor later.
    * MW: Working software that earns money creates a base for further improvements. To balance speed and perfectionism is continuously important.
    * Examples: Release early release often, "known bugs". Below the line a certain degree of technical debt is cheaper.
    * Examples MW: prioritize everything and anytime and weight it up to the alternatives. Don't loose yourself in details.
    * Links:
    * Comments/Discuss:
      * CR: "Prioritize everything" is a good practice but neither pragmatic in the sense of the dimension nor  a design decision. Balancing I and P is not P.
  * Customer Focus
    * CR: This is not what the customer pays us for!
    * Concrete MW: If something is not requested, there has to be a very good reason to do it. Anything in addition costs additional time (also for removing or maintaining it), introduces a risk of faults and puts you in charge for it. Continuously remember what was requested e.g. by looking into the requirements or into the contract. 
    * Long CR: If something is not requested, there has to be a very good reason to do it. Anything in addition costs additional time (also for removing or maintaining it). It creates additional risk of more bugs and makes you responsible for it. Continuously remember what was requested e.g. by looking into the requirements or asking the customer. 
    * Links:
    * Comments/Discuss:
      * CR: Your description is longer. But why should it be better?
      * MW: done from my side.
      * CR: I've added "maintaining it"; A failure is rather an incident. A fault is a bug; What do you mean by "Also think about who is owner or responsible for additions." 
      * In shorter sentences. Furthermore: to put someone in charge = to let/have someone do something. I guess you rather meant responsibility.
  * In the Concrete Case
    * Your arguments are valid but in the concrete case the advantages won't be important
    * 
    * Links:
    * Comments/Discuss: 
      * MW: would I replace by the next one.
      * CR: I like this argument more because it is a pragmatic argument that often convinces me.
  * Good is good enough
    * MW: Getting lost in details or alternative solutions often only takes time but does not deliver any advantage. To balance value and effort is continuously important.
    * Examples: avoid complex refactoring without any measurable value; senseless metrics like 100% test coverage, unit tests for getter/setter; completely rewriting because fit better to own style
    * Links:
    * Comments/Discuss:
      * CR: This is essentially the same as customer focus, isn't it?
  * ~~Make or buy~~
    * MW: Doing it by your own normally takes most time. Someone often has a solution you can buy or adept and save time.
    * Examples: use code snippets, templates or libraries; evaluate licensed software as well
    * Links:
    * Comments/Discuss: 
      * CR: this is not an argument but one of the solutions which might be discussed. Can be a question or an action but if faced with a concrete design decision between two solution one would never use this as an argument for one of them.
  * Fail fast / get Feedback often
    * MW: Deliver often gives fast and authentic feedback from those who use it and not only from developers who are not the real target group.
    * Comments/Discuss: 
      * MW: maybe not that important
      * CR: problem is: you won't get feedback for any design decision that is not at the interface.
  * YAGNI: You ain't gonna need it
    * CR: It's a waste of time and you even have to maintain it
    * Examples: Avoid implementing unrequested features, unused configurability, ...
    * Links:
    * Comments/Discuss: 
* Technologic
  * Don't invent the wheel twice
    * CR: If it's already solved, it's probably solved in a better way than we will manage to do in the time we have
    * MW: Many challenges have already been implemented. Doing it again is a waste of time and often leads to  worse solutions than already established ones.
    * Examples: Use established libraries, frameworks; have a look at research papers
    * Links: KISS, GP
    * Comments/Discuss:
      * Why should your sentence be better? 
  * If it hurts, do it more often.
    * CR: Typically it's easier and less effort to go small steps continuously than to wait until there is a huge gap to bridge. The pain will be bigger if we wait.
    * Examples: Update dependencies regularly, refactor continuously, merge often, release early, release often
    * Links:  
    * Comments/Discuss: MW: great.
  * We will never know if we don't try
    * CR: Sometimes you have to experiment to find something out. Later we can refactor in the one or the other way.
    * Examples: Try new frameworks and libraries, new coding guidelines, new architecture styles, etc.
    * Links:
    * Comments/Discuss: MW: great.
  * Don't get left behind
    * CR: Progress must not be ignored in a competitive environment.
    * ~~MW: Progress comes with great opportunities.~~
    * ~~Concrete MW: Doing things better, faster, with less effort, etc. is exactly the advantage of new technologies we should respect. Progress must not be ignored in a competitive environment. Also think about running out of support and having the cool stuff instead of the dusty boring ones.~~
    * Concrete MW: New technology is not only motivating but also comes with benefits like more features, more performance, better maintainability, and fixed bugs. Furthermore old technology won't be supported for much longer. Continuously challenge existing solutions by evaluating alternatives.
    * Examples CR: New technology is not only motivating but also comes with benefits like more features, more performance, better maintainability, and fixed bugs. Furthermore old technology won't be supported for much longer, old versions may not be downloadable anymore, old docs are harder to find, and new people don't know the old stuff anymore.
    * Links
    * Comments/Discuss: 
      * MW: would give it another direction. The power of the new things is missing instead
      * CR: good!
      * CR: Are you sure you wanted to say achievement? Does not make much sense here. How about this instead?
* Robust
  * Existing Knowledge and Experience
    * CR: If we use the technology, we have the most experience with, we will be faster and have fewer bugs. 
    * MW: If we use the technology, we have the most experience with, we will be faster and have fewer bugs. Comprehension of knowledge bandwidth should be respected as well.
    * Examples: Stick to old but known technology, don't experiment
    * Links:
    * Comments/Discuss: 
      * MW: added "Comprehension of knowledge bandwidth should be respected as well."
      * CR: Sorry, but I don't understand what this should mean.
  * Instability Risk
    * CR: Experimenting can be risky
    * MW: Using bleeding edge technology or one you have no experience with often results in teething problems or other unknown problems.
    * Examples: Unstable software, beta versions, more bugs, unknown problems, teething problems
    * Links:
    * Comments/Discuss: 
      * MW: yours was to abstract for me.
      * CR: As I've said, I think abstract is good here. 
  * ML: Murphy's Law
    * CR: Avoid possibilities for something to go wrong or to get misused.
    * ~~Concrete MW: To avoid misuse one can restrict usage by less complexity, methods, parameters, combinations or by adding precise documentation, usage of a common naming scheme and defensive programming. Best would be that the intuitive way is the correct one.~~
    * Concrete MW: If you allow to inject malicious code into a string someone will do it. Allow anybody only to do it the right way and exclude all other ways. Helpful is usage of defensive programming, immutability, a common naming scheme as well as to avoid duplication and complexity.
    * Examples: Use defensive programming, final, immutability, a common naming scheme, avoid duplication and complexity. If something can go wrong, it eventually will go wrong, so better avoid that.
    * Examples MW: use logging, apply metrics
    * Links: MP
    * Comments/Discuss: 
      * MW: explained a bit more detailed.
      * CR: Sorry but I don't think this is better understandable. Even with corrected grammar. Concerning examples: are these typical design decisions? It's robust behavior, for sure, but...
      * CR: Best would be that there is no way to do it wrong. If there is a counterintuitive wrong way, somebody will use it. How can you restrict usage by less complexity?
  * Apply Standards
    * CR: Sticking to standards makes systems easier to understand and reduces bugs
    * MW: A given standard helps to apply a common structure which leads to more unity, better understanding and fewer bugs.
    * Use standard technologies, standard architectures, standard coding styles, standard formatting, standardized checklists, etc.
    * Links
    * Comments/Discuss: 
      * MW: shouldn't it be expressed in argument format like: (there is) a standard (that) helps us sticking to given rules/structure which leads to more unity and less bugs.
      * CR: I don't understand what you mean.

Missing: IH/E, EUHM, IAP, PSU

## Other Cards

* MW: just to remember: an action should instruct someone doing soemthing. No soft phrases. 

* Action
  * Need a Break
    * I cannot concentrate anymore. Let us have a short break.
  * Second Opinion 
    * We cannot agree. Let's get some help.
  * Team decision
    * The decision is too important to take alone. Let's have the whole team decide (e.g. by a dot vote).
  * Flip a Coin
    * The difference between the competing solutions is not worth the discussion. Let's flip a coin.
  * Client Decides
    * The client who calls the API knows best how the ideal API should look like.
    * MW: Instead of defining it ourselves let us ask our clients how they will use it and if it will fit to their considerations and use cases.
  * Product Owner Decides
    * This has a significant impact on functionality or business. Let us involve the product owner in the decision.
  * Missing Information
    * Do we have enough information to make the decision? Let us gather more information (e.g. digging deeper into the system or by requirements engineering).
  * Defer Decision
    * Do we need to make this decision now? Let's defer the decision. Our future selves will know more.
  * Research
    * Has somebody already solved the problem? Maybe there is a pattern? Let's do some research.
  * Divide and Conquer
    * Actually we are mixing up two aspects or two decisions here. Let's discuss them separately.
* Questions
  * What's the best solution for the client?
  * What would be the best for the customer?
  * How important is the decision?
  * Is there a third solution?
  * What will happen if we make the wrong decision?
  * What will happen if we don't decide right now?
  * Is there an architectural constraint we missed?
  * Do we miss each others point?
  * Are we on the right way or did we miss the focus? 

## Scenarios to test against
* Microservice vs. monolith? 
* Abstract from framework/API by using an additional abstraction layer