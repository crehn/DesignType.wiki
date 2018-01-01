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
    * Links: **KISS**, **LC**, **RoP**, **FP**
    * Comments/Discuss: 
      * Closed with status: finished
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
      * Closed with status: finished
  * **FP: Flexibility Principle**
    * Short: Flexible solutions can be changed more easily.
    * Long: While it is often not necessary to implement a fully generic solution, in many cases it is important to be flexible. Even if a generic solution isn't implemented right away, it must still be possible to do so. E.g. if you don't want to implement runtime-configurability, at least have a constant ready to be made configurable. Make sure that the solution does not spoil or hinder future changes or enhancements.
    * Links: **LC**, **ML**, **PED**, ECV
    * Comments/Discuss: 
      * Closed with status: finished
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
       * Closed with status: finished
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
      * Closed with status: finished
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
    * Long: Business success is often built on being faster than competitors. Building minimum viable products and 80%-solutions facilitate a faster time to market. Moreover the best feedback for improvement comes after a release and is rarely designed up front. So avoid perfectionism, release early and often, and accept a certain amount of technical debt.
    * Links: **PoQ**, **CF**, **FP**, **PED**
    * Comments/Discuss:
      * Closed with status: finished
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
    * Short: If it hurts, do it more often
    * Long: Typically it's easier and less effort to go small steps continuously than to wait until there is a huge gap to bridge. The pain will be bigger the more you postpone it – break the cycle and update to new versions, refactor regularly, merge and release early and often. Doing something more often, leads to more practice and fewer mistakes.
    * Links: **PoQ**, **PED**, **CF**, IR
    * Comments/Discuss: 
      * Closed with status: finished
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
    * ~~Short MW: Being familiar with a topic speeds up~~
    * Short CR: Using well-known technology results in fewer bugs. Don't experiment.
    * Long: Well known technologies are easier to handle and have fewer or already known bugs. If you use unfamiliar technology, you most likely won't do that well at first. This results in even more bugs and worse design. So better use those technologies that all (current and future) developers are most familiar with.
    * Links: **TP**, **ML**, IR, MIMC
    * Comments/Discuss: 
      * CR: I'm not sure if I understand your point correctly. Do you think of the problem that there should not be too many technologies in a team (i.e. MIMC)? 
      * MW: I see two points there: Use familiar technology (easier, less bugs, all know it, etc.) and don't use too many technologies because of the risk that at some time you will have knowledge monopolies because not everybody is capable to know all. And additionally more risks by complex integration of multiple technologies - but I would miss this (because this is content of MIMC).
      * CR: I've tried to rephrase that so it's better understandable. 
      * MW: I'm not really sure if we shouldn't split it in two. "Use Familiar Technology" does not really express the point "limit the number of technologies". I would extend your short to: "Don't experiment too much."
      * CR: I've split the argument as you've suggested. Concerning the "too much": You could add this to almost every argument as taking a single principle to the extreme typically results in neglecting other principles. Softening the wording weakens the argument. 
      * MW: normally I would say yes to "Softening the wording weakens the argument". But in this case not. Having an argument that always and only recommends to use familiar technology in the heavy changing IT world is out of touch with reality. Everybody should know that there is no way to always skip technologic progress but it must not be default to do experiments all the time. This is why I would like to have it here and here only.
      * CR: Absolutely the same holds true for RoP (using always the most generic and powerful solution is equally harmful) and RoE, PoQ, UP, TP, ... Your urge to soften this principle comes from your experience that UFT and TP need to be balanced. If you really insist, we can add the softening. But I don't think it helps.
      * MW: In this case I would insist. You convinced me in all the other cases not to soften but here I think it is essential. I also would not like to escalate discussions by extreme positions. Concept of the cards is to have clear arguments (using the WHY) but not too idealistic positions. Alternative is to stroke the "Don't experiment" because it is a negative argument that only heats up the discussion emotionally. 
  * Limit number of Technologies
    * Short: 
    * Long: Limit the number of technologies so the whole team can be proficient in using them.
    * Links: MIMC
    * Discussion
      * CR: Robust or Simple? Anyway it's a specialization of MIMC
      * MW: jepp, was good to split because it is an own argument. I would prefer Robust because MIMC is already a Simple argument that surely links to this one but the main aspect of it is the risk you can get with too many technologies in one team. Means instabilites by too many combinations, lack of knowledege in cases of sickness or vacation, lack of details depth, etc.
      * MW: BUT: I am currently not sure if UFT is more valuable than this (means for the basic deck).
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
       * Closed with status: finished
  * **Flip a Coin**
    * Short: That's not worth the discussion.
    * Long: In some cases the difference between several solutions is negligible. Or both the solutions have their pros and cons without one being superior to the other. It is then better to just take the decision by flipping a coin than to waste time in a lengthy and pointless discussion.
    * Discussion:
       * Closed with status: finished
  * **Mediator**
    * Short: We cannot agree. Let's get some help.
    * Long: Sometimes a discussion gets stuck. In these cases it is often advisable to ask another colleague for an opinion or mediation. Usually a colleague who hasn't already participated in the discussion, adds a new, unbiased perspective.
    * Discussion:
       * MW: I would add: Someone else often comes with a new, independent and objective perspective and is normally not too focused on the current problem.
       * CR: put more nicely
       * MW: fine for me. Let's close it.
  * **Divide and Conquer**
    * Short: Actually we are mixing up two aspects or two decisions here. Let's discuss them separately.
    * Long: Design decisions get complicated or stuck if there is actually more than one decision to make. The discussion shifts from one topic to the other and back again. This gets even worse if nobody realizes that there is actually more than one problem. Step back, find out which decisions or problems there are and discuss them separately.
    * Discussion:
       * Closed with status: finished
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
  * **Mutual Understanding**
    * Short: Do we really understand each other's points of view?
    * Long CR: Sometimes a discussion gets stuck because of misunderstandings or misinterpretations. Commonly that's because everyone is busy explaining their own point of view without trying to understand the other. If that's the case, it is necessary to realize that. Otherwise there will be no progress in the discussion.
    * Long MW: Sometimes a discussion gets stuck because no one understands each other or misinterprets. It may help to focus on what others say, to ask for better understanding, to repeat in own words or to ask for a practical example.
    * Discussion:
       * MW: yours is just a typical example but not necessarily helpful for the one who plays the card. And yes - mine tends more to an action but how to ask is maybe also part of questions ;)
       * CR: Questions should be questions. My variant leads to an extremely common reason why there is no mutual  understanding. I've enhanced  my long a bit. Is this better?
       * MW: but it is just one case and misinterpretation or misunderstandings lacks. I already have two questions in my long that can be asked maybe skipping the actions helps to remain a question?
       * CR: This time yours is too abstract. I consider the insight that this is a predominant problem. It may be trivial for us now but a few years ago it was not trivial for me. It was a real insight for me and I want to share that. My first sentence does that. Your first sentence states the obvious. ............ Hm... I realize that I almost fell for this very problem. I wanted to submit now and I've almost forgotten to re-read your point. So if I understand you correctly, you want to have misunderstanding and misinterpretation in Long. I've tried to include that now. Concerning your last sentence: I honestly don't know what you mean by that.
       * MW: Jepp - I registered that this is your personal thing. I like it but like stated before it is only a subset of the whole argument. So your new long is ok for me though I like obvious hints especially for those who have problems with this topic.
  * **Consequences** / What can happen? / What are the consequences?
    * Short: What will happen if we make the wrong decision?
    * Long MW: Think about possible impacts, chances of occurrence, and possibilities to revert. If the consequences are not bad at all, then it might be better to shorten the discussion. If the consequences are severe, there should be some means of mitigation in place. In any case think about the consequences of a decision.
    * Discussion:
       * MW: would prefer another title because short is currently only a repetition of the title.
       * MW: added another long. 
       * CR: Good point about the title. But having a question in Title and Short is confusing. What is the question asked by the card? So better have a title which is not a question itself. Concerning Long: Why is your version better? Mine describes why the question is important. You only claim that it should be asked.
       * MW: ok - mine misses the good end of the consequences. But yours is too abstract for me and therefore not that helpful. I have to think about the card content and then which questions could be helpful - why do I need such a card? Title is for me ok - does not have to be a question itself. And to your long: we already have the WHY in the short. You just added exemplary ways. That about the new long approach?
       * CR: I don't get what you are saying. But I really like the new approach. Let's take it. I've just improved grammar a bit.
       * MW: ok. Let's take it an close it.
  * **The Right Time**
    * Short: What will happen if we don't decide right now?
    * A design decision should be taken as late in the project as possible (see PED). But it's likewise harmful to take it too late. In order to find out if a decision really needs to be made now, think about what will happen, if the decision is deferred.
    * Discussion:
       * MW: Should we really recommend to decide as late as possible??? I would not! But I really like the laste sentence.
       * MW: Shouldn't the title also be a question? Like: Is the right time now?
       * CR: We should absolutely recommend taking a decision as late as possible. In fact that's what PED says. Out future selves can decide better. Moreover the more you structure your software in a way that you can decide on certain things later on, the more flexible you are. Of course there is also a "too late". But deciding too early is equally harmful.
       * MW: being too late means no one can work because nothing it stable. I understand your point but "right time" means both not too early and not too late. Currently the long covers only half the truth. And "as late as possible" implies for me too much shifting into the future '(being lazy to decide). That is nothing I would agree with.
       * CR: And being too early means sticking to a bad decision because the requirements are not stable or we don't understand the system, yet. It's equally harmful. Deciding as late as possible (but not later) is a typical advice for architecture decisions (given by Bob Martin and others). I don't see where Long only covers half the truth. It especially references both sides of the coin.
       * MW: hmm - maybe I did not read correctly or did not understand it or it was too late ;) You are right. Ok. Let's take it. But I see a conflict with the action "Defer Decision". We should resolve this or stroke "Defer Decision"...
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