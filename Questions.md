Legend: M = Mindset; D = Design; C = Code(style)

# Simple vs. Powerful

## Simple
 * I like Source Code that is as simple as possible to guarantee me a good understandability. (M)
 * Simple solutions should be preferred because it can be changed and maintained more easily than all others. (M)
 * Writing complex code is a waste of time. Simple code is faster to write and causes fewer mistakes. (M)
 * The right level of abstraction is not always the highest but the one fitting best to my needs. This is why I avoid dependencies, libraries and complex language features that do not give me a measurable advantage. (D)
 * I avoid implementing features or flexibility that could eventually be useful in the future. I also like to remove all the stuff that is unnecessary in my opinion. (D)
 * I tend to use less inheritance because code is easier to understand/maintain without big hierarchies. (D)
 * A class/method is good for me when it’s small. Large units/modules are a smell. (C)
 * Simple brute-force solutions are slower than complicated algorithms but will work in the first place. (D/C)
 * I like interfaces, classes and methods that are so obvious to use that I often do not even need documentation (like inline comments) because it is self describing. (C)

## Powerful
 * Software is more powerful when it is configurable during runtime so I do not have to change code continuously. (M)
 * Source Code should be flexible that I am able to solve not only one problem but a group of related or slightly different problems. (M)
 * Powerful software enables me to offer extensibility that everybody is able to customize my software to his needs. (M)
 * Investing a bit more time to solve a problem in a generic way enables me to build reusable code I can use anywhere. (D)
 * If there is a library or framework, use it. Don't reinvent the wheel. Building powerful software also means to use powerful building blocks. (D)
 * Performance, scalability, changeability, portability, etc. has to be considered before and during implementation and accompanies me all day. (D)
 * Generics, exceptions, polymorphism, closures, operator overloading, aspect-orientation, reflection, annotations, etc. are powerful instruments I am not afraid for and like to use. (C)
 * I like extremely configurable software like code generators, DSL or build profiles. (C)
 * I use context objects or similar to extract necessary information I can use to distinguish several cases inside my code. This is also a good practice to keep my interfaces stable and my code prepared for changes in future. (D/C)

# Abstract vs. Concrete

## Abstract

 * An object contains all state and functionality it also contains in the real world to remain original. Knowing the real world model helps me finding the related functionality very quickly. (M)
 * For me "good abstraction" means encapsulating internal state and functionality from external behavior to get a clear and decoupled structure. (M)
 * Starting conceptually with a bird's eye view helps me designing a system top down or in other words from an abstract level to technical details. (M)
 * Normally I can omit pure technical motivated classes like Helper, Manager or similar. Refactorings are motivated by changes in the model instead of technical motivated ones. (D)
 * An interface shouldn't expose the inner workings of a module. You also do not know how a clock internally works. (D)
 * My classes and methods are understandable on its own. This means you normally do not have to know the rest of the system. If that's not the case, a suitable abstraction is missing. (D/C)
 * Modeling the real world also means to use real world names and terms in code. (C)
 * Inheritance is a good choice to depict real world dependencies in my code. (C)
 * I use access modifiers (private, protected, public) consciously to expose only mandatory needed state or behavior. (C)

## Concrete

 * Too much conceptual engineering is a waste of time. Requirement changes happen so often that I think it is better to start small and add new features on demand consciously knowing that refactorings are an essential part of evolving the software. (M)
 * In moste cases for me system or technical circumstances wherein the software is running (e.g. app/web server, network protocols, etc.) form the technical structure. (M)
 * Functionality is grouped by technical reasons. Understanding the technical model enables me understanding the whole software. (M)
 * Technical utilities like Builder, Helper and Manager classes support me organizing the functional structure of my software. (D/C)
 * I use interfaces very often to facilitate technical flexibility. (D)
 * Refactorings often have a technical background and I do it continuously during coding to avoid redundancy code or bad code design. (D/C)
 * When I develop new software I normally start with creating a technical working state first and adding the business relevant details afterwards. (D/C)
 * I love to apply commonly known and practice proven technical patterns like typical language features, design patterns or other best practices (it forms my way of coding). (C)
 * You can read good code from top to bottom. And this is for me a good way of understanding it. (C)

#  Pragmatic vs. Idealistic

## Pragmatic

 * For me Software is an instrument to achieve arbitrary goals e.g. satisfy business needs, automate processes. Focusing the goal offers multiple ways to achieve it. (M)
 * External influences like being faster than competitors are often more important to consider then the art of coding. (M)
 * Only necessary things have to be implemented. Technical completeness and symmetry are not that valuable for me. (M)
 * Software Design can evolve step by step or incrementally. For me long time conception is often a waste of time. (D)
 * I often avoid higher levels of abstraction or many iterations of refactorings. (D/C)
 * I pefer to use less but proven development features or methodologies. (C)
 * Sometimes I omit specific time wasting parts like unit tests, a consistent exception handling or (inline) documentation. (C)
 * I use code snippets found somewhere to boost development time and also like to have collection of helpful code snippets up one's sleeve. (C)
 * Because I am flexible in which coding style to use I also adapt fast by investigating and extending software of others. (C)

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


