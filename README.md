# Singly Linked List in C++

C++ implementation of a singly linked list with insertion, deletion, traversal and destructor cleanup.

**Türkçe:** Başa, sona ve düğüm sonrasına ekleme; silme ve listeleme işlemleri içeren C++ bağlı liste örneği.

## Technology

C++ · Pointers · Dynamic allocation

## What it demonstrates

- Insert at the beginning, end or after a chosen node.
- Delete a value and print the list.
- Release allocated nodes in the class destructor.

## Getting started

Use a C++ compiler. From the repository root:

```sh
g++ -std=c++11 -Wall -Wextra "exp1.cpp" -o linked_list
./linked_list
```

On Windows, the executable is normally `linked_list.exe`. Compile examples separately when they each define `main()`.

## Code map

- [`exp1.cpp`](<exp1.cpp>): node structure, linked-list class and demo

## Current scope

A data-structure exercise. A destructor is present; that alone is not a complete memory-safety or copy-semantics guarantee.
