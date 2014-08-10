Legend: M = Mindset; D = Design; C = Code(style)

# Simple vs. Powerful

## Simple
 * Software should be simple in order to be fast to write, maintainable, and low on bugs. (M)
 * Avoid dependencies, libraries and complex language features that do not have a substantial advantage. (M)

 * Don't implement features/flexibility/configurability unless there is a good reason to do so. (D)
 * A class/method is good when it's small. Large units/modules are a smell. (D)

 * Simple brute-force solutions may be slow but will work in the first place. (C)
 * Good code needs almost no documentation. (C)

## Powerful
 * Investing a bit more time to solve a problem in a generic way, saves time in the long run. (M)
 * Extensibility, Performance, scalability, changeability, portability, etc. has to be considered before and during implementation. (M)

 * Make your software extensible, flexible and configurable at runtime so you don't have to change your code continuously. (D)
 * Avoid tight coupling to external systems and services. Use an abstraction layer to do so. (D)

 * Generics, exceptions, polymorphism, closures, operator overloading, aspect-orientation, reflection, annotations, etc. are powerful instruments I am not afraid to use. (C)
 * Code generators, DSLs, build profiles and configurable libraries are help solving many problems at once. (C)

# Abstract vs. Concrete

## Abstract
 * Don't look at the code with a magnifying glass. Rather think in terms of abstractions, concepts and models. (M)
 * Establish architectural constraints and check them. Software should be cleanly structured. (M)

 * Each class should represent a real-world concept. (D)
 * When you document software, explain the concepts, layers and dependencies. (D)

 * Also have classes for "small" concepts like `Birthday`, `CustomerNumber`, and `EmailAddress`. (C)
 * When you refactor, always keep in mind the big picture. Every functionality has it's place, every layer it's purpose. (C)

## Concrete
 * Programming is about writing code, not about drawing pictures. (M)
 * Coding is the repetition of writing code and extracting redundancy. (M)

 * It is more important for the implementation to be simple than for the interface. (D)
 * When you document software, explain the classes and methods. (D)

 * The best way to understand software is to read the code. (C)
 * You can refactor code without completely understanding it. (C)

#  Pragmatic vs. Idealistic

## Pragmatic
 * Software is an instrument to achieve a certain goal e.g. satisfy business needs, automate processes, etc. (M)
 * An 80% solution now is often better than a 100% solution next month. (M)

 * Only necessary things have to be implemented. Technical completeness and symmetry have no value on their own. (D)
 * You don't need fancy frameworks, programming language features and complicated structures to fulfill a task. (D)

 * Sometimes it is necessary to omit certain time consuming tasks like unit tests, consistent exception handling or documentation. (C)
 * I don't have to understand all the code I find in the Internet. If it works, it's good and it makes me more efficient. (C)

## Idealistic

 * I do things right not only 80 percent because absence of necessary details lead to high maintenance efforts. (M)
 * I like to have a well structured plan or concept instead of an evolutionary manner. (M)
 * When I join discussions about the right technical way I argue vehemently for my position knowing there is exactly one perfectly fitting solution. (M)
 * I often use language features or design patterns exactly like they are really intended. I don't like misuse of programming language constructs, frameworks, patterns or concepts. (e.g. don't say REST when it's actually not). (D)
 * I develop in an creative way using a variety of many technical features. (D)
 * For me code duplications are an indicator for a bad programming style. (D/C)
 * I take time to think about the right names of variables, methods and classes. (C)
 * For me code is good, when it's symmetric and follows a clear structure. Classes should have all expected methods (e.g. don't implement a class for complex numbers which can add but not subtract). (C)
 * There is also a cognizable symmetry in combination of several language features like Generics combined with Annotations. (C)


#  Technologic vs. Robust

## Technologic

 * I am close to the pulse of time to get to know the new and fancy things that maybe offer such worthwhile advantages like making legacy systems/software obsolete. (M)
 * New concepts and functionalities always offer new opportunities I can use to be better, faster or smarter than others. (M)
 * My experience embraces a broad bandwidth of technologies (maybe not to detailed) where especially the combination offers multiple opportunities. (M)
 * I always have one or more alternatives in mind for solving a problem. (D)
 * I like to integrate new and powerful libraries also in early versions. (D)
 * I am getting bored quickly by usage of typical patterns and I sometimes break them just to demonstrate that there are alternative ways. This is also a good way to open the mind of others (D).
 * I have no problem with adapting very fast to foreign software and foreign coding styles and often change my own one depending on current circumstances/personal feelings.(C)
 * I like to develop code that optimal combines several approaches. (C)
 * Code does not have to be symmetric at all. It is absolutely enough having the functionality symmetric I currently implement. (C)


## Robust

 * Well known and commonly used technologies are community proved stable. That is mostly less painfull than buggy beta versions of up-and-coming libraries. This is important for me to assure to pick the right technology or methodology (M)
 * The usage of too many different technologies or libraries lead to knowledge monopolies in a team. This is why I like to keep it clearly arranged. (M)
 * I am always a bit skeptical about changes and new ideologies and verify it hardly from begin on until the time I personally feel safe. (M)
 * I avoid magic changes during runtime like bytecode manipulation or aspect orientation but use clearly defined configuration/extension points. (D)
 * I consider structured logging, exception behavior and testing strategies during the design of software being aware that the software will be a running black box for operators. (D)
 * Together with the team I often define specific rules to establish a common base standard (e.g. code formatter, check style, etc.) (D)
 * I rather write a few lines of code more instead of using another library. (D/C)
 * In my code I verify parameters from outside as well as different system behaviors during runtime that can affect my software. This is to protect source code from malicious input and to minimize root cause analysis up front. (D/C)
 * I often use inline comments and documentation to avoid forgetting the details or the context of the design decision. (C)


