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
 * Bad quality will kill you in the long run. (M)
 * Each piece of functionality has it's place where it belongs to. It should be implemented exactly there. (M)

 * Don't misuse programming language constructs. Don't misuse frameworks, patterns and concepts. Don't say REST when it's actually not. (D)
 * Symmetry is a sign of a good design. (D)

 * Avoid duplication. Period. (C)
 * If in doubt, invest two more minutes for finding a good identifier. If there is no good identifier, that's a sign that the abstraction is wrong. (C)


#  Technologic vs. Robust

## Technologic
 * Technology evolves. We should, too. (M)
 * Move fast and don't fear breaking things. (M)

 * Upgrading technology regularly is easy as it's always a small step. Waiting for too long creates huge unnecessary efforts. (D)
 * Try out new frameworks, libraries, design strategies, and languages. Even if you won't use it in practice, it's good to look left and right. (D)

 * Also a coding style can evolve. Change is good and there is no shame in learning. (C)
 * Programming language constructs like Generics, Annotations, Lambdas, etc. are there for a reason. Don't be afraid to use them. (C)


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


