OOAnimal
========

OOAnimal provides a simple wrapper for implementing classes in C. This method enables single inheritance, traits, function overriding, polymorphism, and aggregation. Since I developed this standard for use in embedded applications there is no dynamic memory allocation. However, an object can still be allocated on the heap, like any other data type. 

In the OOAnimal folder is an eclipse project which demonstrates how to use the class wrapper (no traits). I used Eclipse 3.8 on Lubuntu. In the CommandLineCompile folder is a Makefile to run the project from the command line.

In the OODragon folder is an eclipse project which demonstrates how to use the class and trait wrapper. Like the OOAnimal folder, I used Eclipse 3.8 on Lubuntu.

OOAnimal is licensed under the GNU General Public License v2. I did this so hopefully everyone can use these wrappers in their projects.

##Syntax

The compiler will give several "warning: assignment from incompatible pointer type" using this standard. Adding type casts will remove these warnings, but it makes no difference to the functionality.

##Draw Backs

This standard increase the size of the code base due to each object containing function pointers to each of its methods. There is also the run time cost of dynamic linkage. Finally, there is overhead when calling an objects functions. This is because a pointer to that object has to be put on the stack.