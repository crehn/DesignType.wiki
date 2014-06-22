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
 * Design only focused on current requirements, nothing foresighted
 * This may lead to a higher cost at the end
 * Design changes often with new requirements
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
 * Higher complexity results in more implementation faults
 * Code is not always easy to understand 
 * Maintenance costs time especially for less experienced developers
 * Code maybe solves more problems as needed
 * (P) There is a risk of losing focus on the real goal


# Abstract vs. Concrete

## Abstract

### Advantages
 * Well structured solutions
 * (P) Have an overview of the whole system
 * (P) See indirect consequences of changes and decisions

### Disadvantages
 * (P) Tend to loose the focus on the concrete requirements

## Concrete

### Advantages
 * (P) Are good at refactoring code
 * (P) Can work on code they don't understand completely

### Disadvantages
 * (P) Tend to loose sight of the big picture

#  Pragmatic vs. Idealistic

## Pragmatic

### Advantages
 * Very fast in delivering solutions.
 * Focusing the requester's and/or the customer's needs.
 * Investigating foreign code works very easy.
 * Very easy adaptable to any software or team.
 * Often have a wide overview of technologies and methodologies. 

### Disadvantages
 * It is possible code is used that has not been understood. 
 * There is a risk of developing onions by adding layers surround existing code instead of refactoring the design.
 * There is a risk of ignoring predefined rules (e.g. architectural design) for succeeding working software.
 * Code duplications can be accepted to develop faster instead of delaying with refactorings.
 * Sustainability is often sacrificed for fast development that often costs time during maintenance.
 * Often no deep detail knowledge available.

## Idealistic

### Advantages
 * Often very fast in technical issues.
 * Are very familiar with several developing techniques and often know many languages.
 * Can pick out of a big repertoire.
 * Code is structured symmetric and has a natural balance.
 * Have a very good overview over the whole code and know what is still improvable.
 * Always know weaknesses of code and not satisfied non functional requirements.
 * Focus not only on functional code but also on several aspects like logging, exception handling, defense programming, test strategy, etc.

### Disadvantages
 * There is a big risk of losing focus of the real goal if it is not a technical one.
 * Achieving code perfection costs much time because coding is only one aspect that has to be considered.
 * Often blind for everything besides technics.
 * Depending on others there is a risk of unsolvable design conflicts that can lead to religious discussions.
 * Not everybody especially less experienced developers understands the code.