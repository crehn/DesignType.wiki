(P) not an aspect of the design but one of the person

# Simple vs. Powerful

## Simple

### Advantages
 * Self-explaining, straight-forward solutions
 * Thus the code is easy to maintain
 * Less overhead code
 * Simple code is easier to write so there are fewer bugs
 * (P) Can avoid complexity

### Disadvantages
 * Design only focused on current requirements, nothing foresighted. This means new requirements often require design changes.
 * Less foresighted designs may lead to effortsome changes (higher cost in the long run)
 * Less personal challenges.
 * Simplicity needs time

## Powerful

### Advantages
 * General solutions, i.e. solve many similar problems with same code
 * Flexible solutions, i.e. have code which is easily adaptable to similar problems
 * Satisfy more clients/customers with the same software
 * Offers extensibility and flexibility for individual customization
 * Once designed interfaces remain quite stable
 * (P) Can deal with highly complex legacy systems

### Disadvantages
 * Especially at the beginning powerful solutions take quite some time to implement
 * Flexibility and generality often results in higher complexity with the risk of more implementation faults
 * Code is not always easy to understand 
 * Maintenance costs time especially for less experienced developers
 * Code maybe solves more problems as needed
 * (P) There is a risk of losing focus on the real goal


# Abstract vs. Concrete

## Abstract

### Advantages
 * Well structured solutions
 * Produce reusable and self-containing modules
 * (P) Have an overview of the whole system
 * (P) Take care of and are familiar with conceptual work
 * (P) See indirect consequences of changes and decisions

### Disadvantages
 * Finding the right abstraction takes time
 * (P) Tend to overengineer or to complicate software
 * (P) Tend to loose the focus on the concrete requirements

## Concrete

### Advantages
 * Develop and deliver incrementally
 * Keep software technically flexible and extensible
 * (P) Are good at refactoring code
 * (P) Can work on code they don't understand completely
 * (P) Typically very familiar with many technical mechanisms and methodologies

### Disadvantages
 * Often need refactorings to adjust non considered requirements or to close conceptual missings which both needs time
 * (P) Tend to loose sight of the big picture
 * (P) Tend to loose business focus by focussing on technical details

#  Pragmatic vs. Idealistic

## Pragmatic

### Advantages
 * (P) Very fast in delivering solutions
 * (P) Focuses the requester's and/or the customer's needs
 * (P) Adapt easily to any software or team
 * (P) Frequently uses code snippets to solve a problem fast

### Disadvantages
 * There is a risk of developing onions by adding layers surround existing code instead of refactoring the design (caused by ignorance of the existing code)
 * Less understandable solutions
 * Thus less maintainable
 * Predefined rules (e.g. architectural constraints) are sometimes ignored in order to get something working
 * Code smells can be accepted to develop faster instead of delaying with refactorings
 * Sustainability is often sacrificed for fast development that often costs time during maintenance
 * (P) Often lack deep detail knowledge

## Idealistic

### Advantages
 * Code is structured symmetrically and has a natural balance
 * (P) Are familiar with several developing techniques and often know many languages
 * (P) Always know not satisfied non-functional requirements and other weaknesses of the code 
 * (P) Focus not only on functional code but also on several aspects like logging, exception handling, defensive programming, test strategy, etc.

### Disadvantages
 * Achieving code perfection costs much time because coding is only one aspect that has to be considered
 * Striving for completeness may lead to complexity.
 * (P) There is a risk of losing focus of the real goal if it is not a technical one
 * (P) Often blind for business needs
 * (P) Depending on other team members there is a risk of unsolvable design conflicts that can lead to religious discussions 
 * Achtung: Kopfmonopole möglich je nach Kombi.

#  Technologic vs. Robust

## Technologic

### Advantages
 * Code is kept up to date and improved continuously
 * (P) There is a chance of evolving systems or the way of thinking to the next level.
 * (P) Have a broad overview of technologies and methodologies
 * (P) Are very creative in finding solutions
 * (P) Like reading foreign code
 * (P) Are good in building glue code to integrate several approaches/libraries

### Disadvantages
 * There is a risk of riding the wrong horse which makes further changes necessary
 * Maintenance tasks like frequent version updates take time
 * Code tends to become less symmetric and consistent because new technologies or styles are introduced
 * (P) Applying several developing techniques, libraries, frameworks or language features can lead to complexity.
 * (P) Tend to waste time by playing around with new stuff
 * (P) There is a risk of losing focus of the real goal
 * (P) Can become unsatisfied if there are too many restrictions

## Robust

### Advantages
 * Think in a variety of dimensions not only in coding (also think for failure handling and documentation)
 * Deliver stable and well proven software
 * Evaluate exactly before using new things
 * Establish a common mindset/ruleset everybody knows about
 * Automate wherever possible to avoid manual mistakes
 * Focus not only on functional code but also on several aspects like logging, exception handling, defense programming, test strategy, etc.

### Disadvantages
 * Develop time is not the fastest
 * Tend to over engineer or to overprotect code
 * There is risk of losing contact to current state of technologies or methodology
 * Can tend to be too conservative regarding decisions
 * Depending on others there is a risk of unsolvable conflicts that can lead to religious discussions