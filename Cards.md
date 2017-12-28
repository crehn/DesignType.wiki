## Dimension Cards

Common comments:
* MW: would prefer a bit more concrete arguments. Only having the definition of principles is often too abstract. The "why" must not be missing. Conclusion: have a **short** and a **long** definition (last one contains the why and ist more self-explanatory)
* MW: marked all finished ones bold.

* Simple
  * **KISS: Keep It Simple Stupid**
    * Short: Simple means readable, maintainable and less error-prone. Overengineering is harmful.
    * Long: Complex code typically contains more bugs and it has to be maintained (maybe even by other people). To others it may seem obscure which can lead to frustration and bad code quality. Striving for simplicity means to avoid inheritance, low-level optimization, complex algorithms, fancy (language) features, configurability, etc.
    * Links: **RoP**, **CF**, NFR, MP
    * Comments/Discuss: 
      * Closed with status: finished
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
  * **RoE: Rule of Explicitness**
    * Short CR: Explicit solutions are less error-prone and easier to understand and debug.
    * Long CR: Implicit solutions require the developer to have a deeper understanding of the module, as it is necessary to “read between the lines”. Explicit solutions are less error-prone and easier to maintain. So better avoid configurability, unnecessary abstracts and indirection (events, listeners, observers, etc.).
    * ~~Long MW: If you describe something theoretically and abstract others will not be able to follow the idea in total and for the concrete case. Coding it explicit means doing it for the current case so no one has to interpret and is able to understand it. Avoid indirections like abstractions, injections, indirections (events, listener, etc.) to be more explicit in code.~~
    * Links: **KISS**, **LC**, **RoP**, **FP**
    * Comments/Discuss: 
      * CR: +less error-prone, +maintainability, more concise explanation
      * MW: ok for me. Let's close it.
  * PLS: Principle of Least Surprise
    * CR: In interface design, always do the least surprising thing. Surprises create bugs.
    * MW: Fancy features often come with bad surprises like being harder to understand/debug or bugs.
    * Examples: Avoid complex language features, strive for readability instead of brevity
    * Links:
    * Comments/Discuss:
      * CR: Again we both mixed a principle up with KISS. Here is another try.
* Powerful
  * **RoP: Rule of Power**
    * Short: Foresighted, generic solutions are reusable and future requirements will be addressed, too.
    * Long: A powerful solution is better than a less potent one. Foresighted solutions reduce the necessity of refactoring and are more stable over time. Generic solutions often need less code and additionally offer extensibility by design. So better use abstractions, indirection, GoF patterns, polymorphism, etc.
    * Links: **KISS**, **DRY**, **FP**, **RoE**
    * Comments/Discuss: 
      * CR: new Name: RoP. This name explains better what this principle is about: powerful solutions -- not just using generics or similar language features.
      * MW: ok for me. Let's close it.
  * **FP: Flexibility Principle**
    * Short: Flexible solutions can be changed more easily.
    * Long: While it is often not necessary to imple-ment a fully generic solution, in many cases it is important to be flexible. Even if a generic solution isn't implemented right away, it must still be possible to do so. E.g. if you don't want to implement runtime-configurability, at least have a constant ready to be made configurable. Make sure that the solution does not spoil or hinder future changes or enhancements.
    * Links: **LC**, **ML**, **PED**, ECV
    * Comments/Discuss: 
      * MW: Closed with status: finished
      * MW: also the shortened long one is ok for me. Let's close it.
  * NFR: Non-Functional Requirements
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
      * CR: See RoP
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
  * ~~Architectural Constraints~~
    * CR: Establish architectural constraints, obey and check them. A strict structure keeps the code maintainable and avoids bugs.
    * Short MW: Architectural constraints shape the base structure
    * Long MW: Each software should follow some basic rules like avoiding circular dependencies, bypassing a layer, or the like. Establish and conitnuoulsy obey and check this rules to keep code and application maintainable and avoid bad hack bugs.
    * Examples: Avoid circular dependencies, don't bypass a layer, Don't use hacks like reflection to circumvent visibility modifiers and constraint checking
    * Links:
    * Comments/Discuss:
      * CR: It's not about misuse. It's about structure.
      * CR: Feedback from Rüdiger: Establishing and adhering to architectural constraints is more a goal than an argument. 
  * **PSU: Principle of Separate Understandability**
    * Short: You shouldn't need to know other parts for understanding this one.
    * Long: Each method, class, artifact, service, etc. should be understandable on its own. Understanding becomes a lot more difficult if you cannot apply divide and conquer. Furthermore if something is not separately understandable, this typically means either that a part of the functionality does not belong here or the module has the wrong abstraction.
    * Links: **LC**, **PoQ**, MP
    * Comments:
       * MW: for me that sounds like a combination of KISS and HC/LC. Is there any separate benefit?
       * CR: And LC is is a combination on ML and GP. You need to have coupling low so you prevent ripple effects (ML) and ensure that you can change the system in the future easily (FP->GP). Ultimately almost every principle boils down to KISS, GP, and ML. But stating that is quite academic. PSU is applicable in far less situations than KISS, GP, and ML. But applying it is a lot easier. Just like applying LC is easier than deducing the same argument from ML and GP. That's also the point why I value PSU more than MP for Abstract. MP is the typical abstract argument but PSU is easier to apply and thus more helpful.
       * MW: more or less ok for me. Maybe it is just too abstract because an example is missing. Your def could also be used for HC.
       * CR: HC demands that functionality that is together should belong together. PSU demands that everything you need in order to understand a piece of functionality should be together. So PSU and HC are rather complementary. PSU is much easier to explain than to find concise examples. [Examples](http://www.principles-wiki.net/principles:principle_of_separate_understandability) can get lengthy.
       * CR: new short
       * MW: removed "the" in short. Besides this ok for me even if I had a point in one of our mails but does not matter. Let's close it.
  * **LC: Low Coupling**
    * Short: Tight coupling creates ripple-effects and makes the code less maintainable.
    * Long: If you decouple, you don't need to know internal details about other parts of the system. Furthermore it makes you independent from changes in those other parts and maybe even supports reuse. So better use additional layers, indirection, dependency injection, observers, messaging, etc.
    * Links: **KISS**, **PoQ**, **FP**, HC
    * Comments/Discuss: 
      * Closed with status: finished
  * HC: High Cohesion
    * Short MW: keep things together that naturally belong together
    * Long MW: Functionality that is related tightly should kept close to each other. Otherwise unrelated functionality can interfere with each other which can lead to ripple effects due to changes. Having separate methods/classes/packages/artifacts/systems for separate functionality helps.
    * CR: Low cohesion means unrelated functionality can interfere with each other.
    * MW: Everything that is related should be kept together so it can be found more easily and unrelated functionality does not interfere with other code.
    * Examples: Have separate methods/classes/packages/artifacts/systems for separate functionality.
    * Links:
    * Comments/Discuss:
      * CR: HC to the extreme (having everything separate) does not help to find code better. HC often comes with finding code better. But thats because HC often comes with MP.
      * MW: added short and long
* Concrete
  * **DRY: Don't Repeat Yourself**
    * Short: Duplication makes changing the code cumbersome and leads to bugs.
    * Long: Having a functionality more than once means to update or bugfix it at every occurrence which is more error-prone and more effort. Refactorings like method or class extraction may help as well as inheritance, polymorphism and some design patterns.
    * Links: **KISS**, **RoP**, **PoQ**, **ML**
    * Comments/Discuss: 
      * Closed with status: finished
  * ECV: Encapsulate the Concept that Varies
    * CR: Encapsulating the varying parts helps building stable structures that are not overengineered.
    * MW: Encapsulating the varying parts helps building stable parts that are not effected by ripple effects due to changes.
    * Examples: Let code grow naturally, use refactorings like extract method, use GoF patterns, abstract classes, polymorphism ...
    * Examples MW: Use abstract classes or interfaces or the like to encapsulate
    * Links: 
    * Comments/Discuss:
      * CR: I like your description, so I copied and enhanced it.
  * TdA: Tell, don't Ask
    * Short MW: Delegate instead of inlining control
    * Long: Instead of asking a module for information, changing it, and putting it back afterwards, better just  delegate. This reduces complexity in those classes which are already large.
    * Examples: Avoid plain Getters and Setters. Instead of `person.getDateOfBirth()` and computing an age, have `person.getAge()`.
    * Links: 
    * Comments/Discuss:
      * CR: I like your discription better than mine, so I copied and simplified it.
  * **PED: Principle of Evolutionary Design**
    * Short MW: Some designs have to grow by experience and time.
    * Long: Continuous refactoring often results in better designs than big upfront designs. Our future selves will know more than we know today so they shall decide rather than we. So it's best to make an architectural decision as late as possible and let the design and our understanding of the system grow until then. Maybe leave a TODO comment indicating that this needs to be revisited.
    * Links: **LC**, **PoQ**, **EaO**, **FP**
    * Comments/Discuss:
      * MW: last half sentence is a repetition of the statements before. I would maybe write "late as possible but mark the essential parts now and keep it in mind." 
      * CR: "Mark now and keep in mind" is rather a procedural advice rather than an argument for or against a solution. Instead I've tried to reduce redundancy in the statement.
      * MW: yes - it is not an argument but respecting UP it is a kind of example and thus we have in all other Cards but not here.
      *  CR: As always I value helpful descriptions more than uniform descriptions. We should not add an example unless it helps. UP is a good argument but in the concrete case (Oh, look! I've used the "in the concrete case" argument from pragmatic) there is no real advantage of UP here as nobody will actively compare cards. If you have a helpful example though...
      * MW: and we also have advices in the long versions not only arguments - see "If it hurts, do it more often" with refactor regularly. What is the problem with an exemplary hint? IMO this the most obvious thing you should do if this argument wins. Something like: TODO: we need an decision about X or Y in the near future. So I would just add: "Marking the discussed area and leaving a comment i.e. helps to remember."
      * CR: I've added a sentence which is essentially yours put more nicely.
      * MW: thanks. Ok for me. Let's close it.
* Idealistic
  * **UP: Uniformity Principle**
    * Short MW: Solve similar problems in the same way. 
    * Long CR: Following UP reduces the number of different solutions. There are fewer concepts to learn, fewer problems to solve and fewer kinds of defects that can occur. So have a consistent structure, a consistent naming scheme and use the same mechanisms and libraries everywhere. Prefer using the same approaches and not just similar ones as subtle differences lead to bugs.
    * Links: **KISS**, **ML**, **CF**, RoS
    * Comments/Discuss: 
      * Closed with status: finished
  * **PoQ: Principle of Quality**
    * Short: Bad quality kills us in the long run.
    * Long: It may be faster now but we need to be fast tomorrow, too. Bad quality frustrates maintainers, makes fixing bugs harder and leads to huge efforts for changes. This often starts by being careless once. Don't let a vicious circle begin. Use metrics, adhere to the architecture, have a high test coverage, apply code reviews and continuous refactoring. Don't be lazy.
    * Links: **KISS**, **LC**, **EaO**, **CF**
    * Comments/Discuss: 
      * Closed with status: finished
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
  * **EaO: Early and Often**
    * Short: Going online soon means to get value and feedback soon.
    * Long CR: Business success is often built on being faster than competitors. Building minimum viable products and 80%-solutions facilitate a faster time to market. Moreover the best feedback for improvement comes after a release and is rarely designed up front. So avoid perfectionism, release early and often, and accept a certain amount of technical debt.
    * MW: Working software that earns money creates a base for further improvements. To balance speed and perfectionism is continuously important.
    * Links: **PoQ**, **CF**, **FP**, **PED**
    * Comments/Discuss:
      * MW: jepp. Like the new long and the new title.
      * CR: OK, so we still have to agree on Short. My variant is a bit longer but contains more helpful information and is expressed more straight-forward and with less management language. What are your arguments for your solution?
      * MW: mine is the money ;) But I could live with a shortened version of yours: "Going online soon means to have value and feedback soon." If english is correct ;)
      * MW: ok for me. Let's close it.
      * CR: done
  * **CF: Customer Focus**
    * Short: This is not what the customer pays us for!
    * Long: If something is not requested, there has to be a very good reason to do it. Anything in addition costs additional time (also for removing or maintaining it). It creates additional risk of more bugs and makes you responsible for it. Continuously remember what was requested e.g. by looking into the requirements or asking the customer. 
    * Links: **PoQ**, **EaO**, YAGNI
    * Comments/Discuss:
      * Closed with status: finished
  * In the Concrete Case
    * Your arguments are valid but in the concrete case the advantages won't be important
    * 
    * Links:
    * Comments/Discuss: 
      * MW: would I replace by the next one.
      * CR: I like this argument more because it is a pragmatic argument that often convinces me.
  * ~~Good is good enough~~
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
    * Links: KISS, RoP
    * Comments/Discuss:
      * Why should your sentence be better? 
  * **FRD: Frequency Reduces Difficulty**
    * Short MW: Things become easier with regular practice.
    * Short CR: Taking small steps prevents work from piling up and you gain practice.
    * Long CR: Typically it's easier and less effort to go small steps continuously than to wait until there is a huge gap to bridge. The pain will be bigger the more you postpone it – break the cycle and update to new versions, refactor regularly, merge and release early and often. Doing something more often, leads to more practice and fewer mistakes.
    * Links: **PoQ**, **PED**, **CF**, IR
    * Comments/Discuss: 
      * MW: new short and extended your long one
      * CR: practice is not the main point. It's rather making small steps instead of waiting too long.
      * MW: hmm - I see both points here. Maybe it is not piling up if one will do it more often. Than you have more but smaller pain. But the title implies to avoid pain and this is easier with experience because you make less mistakes. So do it more often - practice. Would not stroke this point completely. I extended my version of long but not sure for the short one. Any idea?
      * CR: rephrased the last sentence of long. "More often implies frequent practice" is a tautology. Also enhanced Short.
      * MW: your long is fine. Your short sounds a bit "bumpy". Would suggest: "Things become easier with regular practice and prevent work from piling up."
      * CR: I don't think it's clumsy (it think that's the [word you meant](https://dict.leo.org/forum/viewUnsolvedquery.php?idThread=598234)). But your sentence is either grammatically or semantically wrong. "Things [...] prevent work from piling up" is probably not what you wanted to say. Another possibility would be to use the old title "If it hurts, do it more often" as a new Short/Catchphrase. It's a nice, memorable phrase and all the details are in Long anyway.
      * MW: ok - let's take "If it hurts, do it more often" as a new Short/Catchphrase and close it.
  * We will never know if we don't try
    * CR: Sometimes you have to experiment to find something out. Later we can refactor in the one or the other way.
    * Examples: Try new frameworks and libraries, new coding guidelines, new architecture styles, etc.
    * Links:
    * Comments/Discuss: MW: great.
  * **TP: Technological Progress**
    * Short: Progress must not be ignored in a competitive environment.
    * Long: New technology is not only motivating but also comes with benefits like more features, more performance, better maintainability, and fixed bugs. Furthermore old technology won't be supported for much longer and new people don't know the old stuff anymore. Continuously challenge existing solutions by evaluating alternatives.
    * Links: **FRD**, **UFT**, IR, RoS
    * Comments/Discuss: 
      * Closed with status: finished
* Robust
  * **UFT: Use Familiar Technology**
    * Short MW: Being familiar with a topic speeds up
    * Short CR: Using well-known technology results in fewer bugs. Don't experiment.
    * Long CR: Well known technologies are easier to handle and have fewer or already known bugs. If you use unfamiliar technology, you most likely won't do that well at first. This results in even more bugs worse design. So better use those technologies that all (current and future) developers are most familiar with. Also limit the number of technologies so the whole team can be proficient in using them.
    * Links: **TP**, **ML**, IR, MIMC
    * Comments/Discuss: 
      * CR: I'm not sure if I understand your point correctly. Do you think of the problem that there should not be too many technologies in a team (i.e. MIMC)? 
      * MW: I see two points there: Use familiar technology (easier, less bugs, all know it, etc.) and don't use too many technologies because of the risk that at some time you will have knowledge monopolies because not everybody is capable to know all. And additionally more risks by complex integration of multiple technologies - but I would miss this (because this is content of MIMC).
      * CR: I've tried to rephrase that so it's better understandable. 
      * MW: I'm not really sure if we shouldn't split it in two. "Use Familiar Technology" does not really express the point "limit the number of technologies". I would extend your short to: "Don't experiment too much."
  * IR: Instability Risk
    * CR: Experimenting can be risky
    * MW: Using bleeding edge technology or one you have no experience with often results in teething problems or other unknown problems.
    * Examples: Unstable software, beta versions, more bugs, unknown problems, teething problems
    * Links:
    * Comments/Discuss: 
      * MW: yours was to abstract for me.
      * CR: As I've said, I think abstract is good here. 
  * **ML: Murphy's Law**
    * Short: Avoid possibilities for something to go wrong or to get misused.
    * Long: If there is a possibility for something to be used in the wrong way (like supplying parameters in the wrong order), it will eventually happen. So better avoid possible future bugs by using defensive programming, final, immutability, a common naming scheme, avoiding duplication and complexity.
    * Links: **KISS**, **DRY**, **UP**, **FP**
    * Comments/Discuss: 
      * Closed with status: finished
  * RoS: Rule of Standardization
    * CR: Sticking to standards makes systems easier to understand and reduces bugs
    * MW: A given standard helps to apply a common structure which leads to more unity, better understanding and fewer bugs.
    * Use standard technologies, standard architectures, standard coding styles, standard formatting, standardized checklists, etc.
    * Links
    * Comments/Discuss: 
      * MW: shouldn't it be expressed in argument format like: (there is) a standard (that) helps us sticking to given rules/structure which leads to more unity and less bugs.
      * CR: I don't understand what you mean.


## Other Cards

* MW: just to remember: an action should instruct someone to do something. No soft phrases. 

* Action
  * **Team decision**
    * Short: The decision is too important to take alone. Let's have the whole team decide.
    * Long: Important decisions which affect many people like architectural decisions, big refactorings, and external APIs should be taken by the whole team. First, this typically results in better decisions. Second, the team will be much more committed to the decision. And third this fosters knowledge transfer.
    * Discussion:
       * MW: great for me.
  * **Flip a Coin**
    * Short: That's not worth the discussion.
    * Long: In some cases the difference between several solutions is negligible. Or both the solutions have their pros and cons without one being superior to the other. It is then better to just take the decision by flipping a coin than to waste time in a lengthy and pointless discussion.
    * Discussion:
       * MW: great for me.
  * **Mediator**
    * Short: We cannot agree. Let's get some help.
    * Long: Sometimes a discussion gets stuck. In this cases it is often advisable to ask another colleague for an opinion or mediation.
    * Discussion:
       * MW: I would add: Someone else often comes with a new, independent and objective perspective and is normally not too focused on the current problem.
  * **Divide and Conquer**
    * Short: Actually we are mixing up two aspects or two decisions here. Let's discuss them separately.
    * Long: Often design decisions get complicated or stuck if it's actually more than one decision to make. The discussion shifts from one topic to the other and back again. Things get especially difficult if two people don't realize that they are actually discussing two different problems. So better first step back and find out which decisions or problems there are.
    * Long MW: Design decisions get complicated or stuck if it's actually more than one decision to make. The discussion shifts from one topic to the other and back again and gets even worse if no one realizes that two different problems are discussed. Step back, find out which decisions or problems there are and solve it independant from each other.
    * Discussion:
       * MW: changed it a bit. Was too repetitive for me and without a clear advice/action.
  * Need a Break
    * I cannot concentrate anymore. Let us have a short break.
  * Client Decides
    * The client who calls the API knows best how the ideal API should look like.
    * MW: Instead of defining it ourselves let us ask our clients how they will use it and if it will fit to their considerations and use cases.
  * Prototype
    * We should try this out using a prototype and decide afterwards
  * Product Owner Decides
    * This has a significant impact on functionality or business. Let us involve the product owner in the decision.
  * Missing Information
    * Do we have enough information to make the decision? Let us gather more information (e.g. digging deeper into the system or by requirements engineering).
  * Defer Decision
    * Do we need to make this decision now? Let's defer the decision. Our future selves will know more.
  * Research
    * Has somebody already solved the problem? Maybe there is a library or a pattern? Let's do some research.
* Questions
  * **Common Understanding**
    * Short: Do we really understand each other's points of view?
    * Long CR: Sometimes a discussion gets stuck because everyone is busy explaining their own point of view without trying to understand the other.
    * Long MW: Sometimes a discussion gets stuck because no one understands each other or misinterprets. It may help to focus on what others say, to ask for better understanding, to repeat in own words or to ask for a practical example.
    * Discussion:
       * MW: yours is just a typical example but not necessarily helpful for the one who plays the card. And yes - mine tends more to an action but how to ask is maybe also part of questions ;)
  * **What can happen?** // What are the consequences?
    * Short: What will happen if we make the wrong decision?
    * Long: Maybe the consequences are not bad at all. Then it's maybe better to shorten the discussion. Or the consequences are severe and there should be some means of mitigation in place. Either way, it is advisable to think about the consequences of a decision.
    * Long MW: What will be the negative impacts? How are the chances that it will occur? Will it be possible to revert it? These and similiar questions should be asked to estimate the situation. 
    * Discussion:
       * MW: would prefer another title because short is currently only a repetition of the title.
       * MW: added another long. 
  * **The Right Time**
    * Short: What will happen if we don't decide right now?
    * A design decision should be taken as late in the project as possible (see PED). But it's likewise harmful to take it too late. In order to find out if a decision really needs to be made now, think about what will happen, if the decision is deferred.
    * Discussion:
       * MW: Should we really recommend to decide as late as possible??? I would not! But I really like the laste sentence.
       * MW: Shouldn't the title also be a question? Like: Is the right time now?
  * **Stakeholders**
    * Short: Do we have the needs of all stakeholders in mind?
    * Long: Some decisions have influence on many stakeholders---some of which are often forgotten. Also think about QA, Ops, etc.
    * Discussion:
       * MW: the same thing with the title: Considered stakeholders?
  * Is there a third solution?
  * What's the best solution for the client?
  * What would be best for the customer?
  * How important is the decision?
  * Is there an architectural constraint we've missed?
  * Are we on the right track or did we lose focus? 


## Scenarios to test against
* Microservice vs. monolith? 
* Abstract from framework/API by using an additional abstraction layer

## Feedback Questions
Ich denke, Feedback sammeln wir auch Deutsch. Das verringert die Hürde.

Karten:
1. Für was habt ihr die Karten verwendet (Mehrfachauswahl möglich):
[ ] Pair Programming
[ ] Code Review
[ ] Diskussion um wichtige Entscheidungen
[ ] ____________________
2. Mit wie vielen Leuten wurden die Karten jeweils eingesetzt (Mehrfachauswahl möglich)?
[ ] Alleine (zum Vorbereiten einer Diskussion ohne Karten, o.ä.)
[ ] 2
[ ] 3-5
[ ] 6-10
[ ] 10+
3. Wie oft habt ihr die Karten benutzt?
_______ mal
4. Wie habt ihr die Karten benutzt? Was waren eure "Spielregeln"? -- Freitext
5. In welchen Situationen haben die Karten geholfen? -- Freitext
6. Wo waren die Karten hinderlich? Was hat nicht gut funktioniert? -- Freitext
7. Gibt es einzelne Karten, die schwer verständlich waren? Welche? -- Freitext
8. Wie habt ihr Decks gebaut und wie groß waren sie? -- Freitext
9. Was wollt ihr uns sonst noch mitgeben? -- Freitext

Matrix:
... eigentlich die selben Fragen wie oben. Nur eben mit "Matrix", statt "Karten": s/Karten/Matrix/g ...