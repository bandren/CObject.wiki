#Syntax and Rules

There are a few rules that need to be followed to avoid issues like the diamond problem. The compiler does not enforce these so i've tried to make them as simple as possible.

* Do not use C++ style comments (// C++ comment) in the definition of class (in the header file)
* A trait cannot use a trait
* A class cannot use a trait which its super class uses. Instead, the derived  class has to use function overriding.
* A class can only inherit from one class (single inheritance)
* All function implementations have to be static
* Function pointer names declared in header must be the same name as static implementation in source
* Class and trait names should be the same as their source and header file names
* Functions must have their first argument be a pointer to their class or trait

These rules are probably confusing right now, but they will be cleared up in the different tutorial pages.