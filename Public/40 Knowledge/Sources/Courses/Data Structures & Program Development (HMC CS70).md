---
type: course
created: 2026-11-23
updated: 2026-12-12
authors:
  - Melissa O'Neill
year: 2023
fields:
  - computer-science
status: read
---
# Summary

Harvey Mudd College's CS 70, Data Structures & Program Development, teaches C++ and uses it to build and analyze data structures. It starts with the language and how C++ programs are built, then covers memory (arrays, pointers, references, and the heap), classes, and generic programming. Its second half analyzes algorithms with asymptotic and amortized complexity and studies lists, search trees, and heaps. The material ingested here is a set of notes taken during the course. They're split into seven units by topic, in the course's order.

The course's C++ syntax is collected in `50 References/C++/`, starting with [[C++ Basics]] and [[Compiling C++]].

# Key Ideas

## Unit 1: C++ Basics and Compilation

- The [[Zero-Overhead Principle]] says a language feature should cost nothing to programs that don't use it, which is why C++ leaves its rules unchecked at run time.
- A program that breaks a rule the language doesn't check has [[Undefined Behavior|undefined behavior]]: the language gives it no meaning at all.
- [[Initialization (Programming Languages)|Initialization]] gives a new variable its first value, as distinct from assignment, and a variable left uninitialized holds an indeterminate value.
- Values move between numeric types by [[Type Conversion|conversions]], which widen without losing information or narrow at the risk of losing it.
- [[Floating-Point Arithmetic]] represents real numbers with a fixed number of significant bits, so most values are rounded.
- A [[Namespace (Programming Languages)|namespace]] collects names under a common name so that names from different parts of a program can't clash.
- [[Separate Compilation]] compiles each source file on its own and links the results, which works because a name can be declared in one file and defined in another (see [[Declaration and Definition]]).
- [[Build Automation]] rebuilds a program from rules about what depends on what, redoing only the steps a change affects.
- [[Black-Box Testing]] checks code only through its interface, so the tests hold for any correct implementation.

## Unit 2: Memory

- An [[Array (Data Structure)|array]] stores a fixed number of values of one type next to each other in memory, so any element can be reached in constant time.
- A [[Pointer (Programming Languages)|pointer]] holds an object's address, and a [[Reference (Programming Languages)|reference]] is another name for an existing object.
- Passing an argument by value copies it, while passing by reference gives the function the caller's own object (in general, an [[Evaluation Strategy|evaluation strategy]]).
- Every object has a [[Object Lifetime|lifetime]] of allocation, initialization, use, destruction, and deallocation, and where its memory comes from decides when each happens.
- An expression either names an object with a location or produces a temporary result (see [[Lvalues and Rvalues]]).
- [[Dynamic Memory Allocation]] creates objects on the heap that live until the program frees them, at the risk of leaks and dangling pointers.
- The principle of [[Ownership (Memory Management)|ownership]] gives every heap object a single owner responsible for freeing it.

## Unit 3: Classes

- A [[Class (Programming Languages)|class]] bundles data with the functions that operate on it, and hides what other code shouldn't depend on.
- An [[Abstract Data Type|abstract data type]] separates what a data structure promises (its interface) from how its data is organized and its operations work.
- A [[Constructor (Object-Oriented Programming)|constructor]] begins an object's lifetime by initializing it, and a [[Destructor|destructor]] ends it by cleaning up what the object holds.
- Copying an object that owns other data requires a [[Deep and Shallow Copy|deep copy]], or the copies end up sharing what each thinks it owns.

## Unit 4: Generic Programming and Polymorphism

- [[Polymorphism (Computer Science)|Polymorphism]] lets one piece of code work with values of many types, in three kinds: subtype, parametric, and ad hoc.
- [[Parametric Polymorphism]] writes one definition with types as parameters, which C++ does with templates.
- [[Function Overloading]] gives several functions one name, chosen by the types of the arguments.
- [[Inheritance (Object-Oriented Programming)|Inheritance]] defines a class as an extension of another, making it a [[Subtyping|subtype]] of that class.
- [[Dynamic Dispatch]] chooses which implementation of a function to run from an object's actual type while the program runs.
- An [[Iterator|iterator]] marks a position in a collection and steps through its items, whatever the collection's storage.
- A list is stored either as a [[Dynamic Array|dynamic array]], which grows by copying into a bigger array, or as a [[Linked List|linked list]] of separate nodes, with opposite strengths.

## Unit 5: Asymptotic and Amortized Analysis

- [[Asymptotic Analysis]] describes how an algorithm's cost grows with its input, ignoring constant factors and smaller terms.
- An algorithm's cost can differ between its [[Best, Worst, and Expected Case|best, worst, and expected cases]], and an analysis must say which it describes.
- [[Amortized Analysis]] bounds the total cost of a sequence of operations, so rare expensive operations are paid for by cheap ones.
- Linear data structures, such as [[List (Abstract Data Type)|lists]], [[Stack (Abstract Data Type)|stacks]], and [[Queue (Abstract Data Type)|queues]], keep items in order.
- Associative data structures, such as [[Set (Abstract Data Type)|sets]] and [[Associative Array|maps]], find items by key.
- No data structure is best for everything, so the choice depends on which operations an application needs (see [[Abstract Data Type#Choosing a Data Structure|Choosing a Data Structure]]).

## Unit 6: Search Trees

- A [[Tree (Data Structure)|tree]] organizes items hierarchically, and the cost of its operations depends on its height.
- A [[Binary Search Tree|binary search tree]] orders its keys so that a lookup follows a single path from the root.
- A [[Tree Rotation|tree rotation]] reshapes a binary search tree without changing its order, and every balancing strategy relies on it.
- Balancing strategies give different guarantees: a [[Randomized Binary Search Tree|randomized BST]] is balanced in expectation, a [[Splay Tree|splay tree]] in an amortized sense, and a [[2-3-4 Tree|2-3-4 tree]] and its binary form, the [[Red-Black Tree|red-black tree]], in the worst case.

## Unit 7: Heaps and Priority Queues

- A [[Priority Queue|priority queue]] always removes the item with the highest priority next, rather than the oldest or newest.
- A [[Binary Heap|binary heap]] encodes a priority queue as a complete binary tree ordered from top to bottom, stored compactly in an array.
- [[Heap Sort]] sorts by building a heap and repeatedly removing its largest item.


