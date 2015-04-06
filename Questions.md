**Please change in the code directly. It's a nice and simple file just containing the statements (`test_yourself_statements.js`). This here is obsolete.**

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
 * Performance, scalability, portability, etc. have to be considered before and during implementation. (M)
 * Make your software extensible, flexible and configurable at runtime so you don't have to change your code continuously. (D)
 * Make yourself independent from external systems. Use an abstraction layer to do so. (D)
 * Generics, exceptions, polymorphism, closures, operator overloading, aspect-orientation, reflection, etc. are powerful instruments that bring up a valuable benefit. (C)
 * Code generators, DSLs, build profiles and configurable libraries can lift you to a higher level of effectiveness. (C)

# Abstract vs. Concrete

## Abstract
 * Don't look at the code with a magnifying glass. Rather think in terms of abstractions, concepts and models. (M)
 * Establish architectural constraints and check them. Software should be cleanly structured. (M)
 * Each class should represent a real-world concept. (D)
 * To document software means to explain the concepts, layers and dependencies. (D)
 * Also "small" concepts like `Birthday`, `CustomerNumber`, and `EmailAddress` should be represented by a class. (C)
 * Each change/refactoring has to be done with the big picture in mind. Every functionality has its place, every layer its purpose. (C)

## Concrete
 * Programming is about writing code, not about drawing pictures. (M)
 * Coding is the repetition of writing code and extracting redundancy. (M)
 * Software is like bushes or hedgerows. It naturally grows in several directions and needs to be trimmed every now and then. (D)
 * To document software means to explain the classes and methods. (D)
 * The best way to understand software is to read the code. (C)
 * You can refactor code without completely understanding it. (C)

#  Pragmatic vs. Idealistic

## Pragmatic
 * Software is an instrument to achieve a certain goal e.g. satisfy business needs, automate processes, etc. (M)
 * An 80% solution now is often better than a 100% solution next month. (M)
 * Only necessary things have to be implemented. Technical completeness and symmetry have no value on their own. (D)
 * Not every task needs a fancy framework or special programming language feature to be accomplished. (D)
 * Sometimes it is necessary to omit certain time consuming tasks like unit tests, consistent exception handling or documentation. (C)
 * It's not a shame to use code snippets you find on the Internet. They can be extremely helpful and boost development speed. (C)

## Idealistic
 * Bad quality will kill you in the long run. (M)
 * Each piece of functionality has its place where it belongs. It should be implemented exactly there. (M)
 * Don't misuse programming language constructs. Don't misuse frameworks, patterns and concepts (e.g. don't say REST when it's actually not). (D)
 * Good design combines precise structure with symmetry. (D)
 * Duplication is the root of all evil. Avoid it. (C)
 * Good identifiers are important. If there is no good identifier, it is a sign that the abstraction is wrong. (C)


#  Technologic vs. Robust

## Technologic
 * Technology evolves. We should, too. (M)
 * Move fast and don't fear breaking things. (M)
 * Upgrading technology regularly is easy as it's always a small step. Waiting for too long makes upgrading hard and painful when it becomes unavoidable. (D)
 * Try out new frameworks, libraries, design strategies, and languages. Even if you won't use it in practice, it's good to broaden your horizon. (D)
 * It is absolutely normal that a coding style changes over time. This just reflects that developers are able to learn something new. (C)
 * New programming language constructs like generics, annotations, lambdas, etc. are there for a certain reason and should be used in this case. (C)


## Robust
 * Never change a running system. (M)
 * Strive towards standardization: Use standard technologies, standard architectures, standard coding styles, standard formatting, standardized checklists, etc. (M)
 * Use stable technology which stood the test of time. Buggy libraries are annoying and new technologies are often just hyped. (D)
 * Better write a few more lines of code instead of adding a dependency to another new library. (D)
 * Defensive programming is an essential part of writing code. (C)
 * Avoid code magic like bytecode manipulation, reflection and aspect orientation. (C)