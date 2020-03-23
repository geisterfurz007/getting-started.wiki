# What is a programming language?
## TL;DR
In simple terms, **a programming language is how you communicate with a computer**. For example, if you want the computer to load an animation, you need a way to tell it to load an animation. 

This is the purpose of a language: to define how you communicate. There are many, many different ways to communicate with a computer, just like there are many, many human languages in the world that all communicate differently.

## Differences between programming languages
Some of the differences between languages can be quite small. Take, for example, displaying text on the screen:


* `Python3: print("Hello, World!")`

* `C:       printf("Hello, World!\n")`

* `Rust:    println!("Hello, World!")`

It's much like how many real languages share similar words.

Then there can be many major differences between languages. It's similar to human languages: the grammar and pronunciations of Romantic and Germanic languages vary significantly, for example. Ultimately, both language families can communicate practically the same messages, just in different ways. One language might have an easier time expressing some ideas than others, or perhaps sounds more elegant in some contexts. You can think of programming languages in a similar way.

## Programming languages vs Human languages
One major difference between human and programming languages is that *programming languages are invented*. They are made with a purpose to solve a certain problem or excel in some aspects better than other languages. Sure, they evolve over time, but they were made with an intent.

**There is no perfect language.** Nothing even close to it. Even when designing a language from scratch with all of the previous knowledge of other languages, there are trade-offs to make, such as:

* Convenience vs Performance
* Control vs Safety
* etc.

Making a language incredibly fast often requires the programmer to more closely interact with the low-level details of the code, for example. There are all sorts of languages, each with their own pros, cons, and intentions.


## Types of programming languages
### Native language
The native language of computers is binary. The only 'person' that can translate to binary code is the "assembler". This translator takes code from the *Assembly* language and turns it into 1's and 0's.

#### Assembly

Think of assembly as telling computers *what* to do, precisely. Take this value from this register, move it to that register. It is essentially binary but in human-readable form. 

Assembly is very rarely programmed in anymore, often only for a small performance gain in an important part of the code (e.g. part of the code that gets called billions of times).

##### Displaying 'Hello, World!'
```
# ----------------------------------------------------------------------------------------
# Writes "Hello, World" to the console using only system calls. Runs on 64-bit Linux only.
# To assemble and run:
#
#     gcc -c hello.s && ld hello.o && ./a.out
#
# or
#
#     gcc -nostdlib hello.s && ./a.out
# ----------------------------------------------------------------------------------------

        .global _start

        .text
_start:
        # write(1, message, 13)
        mov     $1, %rax                # system call 1 is write
        mov     $1, %rdi                # file handle 1 is stdout
        mov     $message, %rsi          # address of string to output
        mov     $13, %rdx               # number of bytes
        syscall                         # invoke operating system to do the write

        # exit(0)
        mov     $60, %rax               # system call 60 is exit
        xor     %rdi, %rdi              # we want return code 0
        syscall                         # invoke operating system to exit
message:
        .ascii  "Hello, world\n"
```


### System languages
These are one layer higher than assembly. They tell the computer *what* to do and *how* to do it. A *compiler* takes the code and translates it to the *assembler*. This translation is an opportunity to perform many, many optimizations.

Languages in this family are extremely quick and actually reasonable for humans to work in, compared to assembly. They often work 'close to metal' and require the developer to be more verbose and specific, with the benefit of having more control and performance.

#### C

**C is the grandfather language**. Many other languages are implemented in C. Learning C provides a strong foundation of how computers work.

It is a general-purpose, low-level language (though high-level compared to assembly). It is simple, fast, and dangerous due to its manipulation of raw memory addresses.

C thinks in actions. An action takes in data and performs some logic. These are called *functions*. 

One note about C's philosophy:
C is *simple stupid*. To solve a problem in C, the philosophy is to write more C code. The language is very simple and lean.
In the following languages (C++, Rust) you will see that they take the 'kitchen-sink' approach: they try to solve problems by adding more language features. They are simply different approaches.

##### Where it's used

* Operating systems (e.g. Linux)
* Embedded systems (e.g. cameras, smart watches)
* Desktop applications (e.g. Photoshop)
* Web browsers (e.g. Chrome)
* ...

##### Displaying 'Hello, World!'
```
#include <stdio.h>

int main()
{
  printf("Hello, World!\n");
  return 0;
}
```

##### Good resources

#### C++

C++ is a highly flexible and efficient language. It was originally made as an extension to C, adding the concept of 'classes'. While C thinks in functions, C++ can think in *objects*, which are like collections of functions and data.

![OOP](https://cdn.ttgtmedia.com/rms/onlineimages/whatis-object_oriented_programming.png) 

It's easier for humans to think of things as 'objects', which made this extension to C quite popular.

In the 2011 release of C++, the language entered the era of "Modern C++", which is considered a completely different language than C and even traditional C++. A large feature set of much-desired functionality was introduced, most importantly allowing safer handling of memory, standardized threading support, and improved performance.

The 2014 and 2017 releases furthered the modern era, with 2020 and 2023 to come. Many online resources and code bases do not utilize modern C++ and thus give a C++ a bad rap of being a legacy language.

*Note: If you want to avoid triggering C and C++ developers, never write the term C/C++ as if they are the same language. They are different philosophies and languages altogether.*

C++ introduces many advanced programming concepts, and is considered by many to be the **most complex programming language in the world**. This is not a bragging point, but rather it shows the amount of complex features the language provides. More and more advanced features are added every release, with no strictly-defined way to use them. This, combined with needing to be backwards compatible to C, makes it a challenging language to learn, but behind it is a lot of technical brilliance.

##### Where it's used

C++ is almost always used over C, since it provides more features and is practically fully backwards-compatible with it. There should be a specific reason to use C over C++, such as compilation size.

* Operating systems (e.g. Linux)
* Embedded systems (e.g. cameras, smart watches)
* Desktop applications (e.g. Photoshop)
* Web browsers (e.g. Chrome)
* Games (often console or PC-based, not web-based)
* Game engines (e.g. Unreal Engine 4, Unity)
* Some GUIs
* Database software
* Advanced computation and graphics
* Enterprise software (also advanced application like flight simulation)
* Libraries (e.g. providing high-performance functionality to others)

##### Displaying 'Hello, World!'
```
#include <iostream>

int main()
{
  std::cout << "Hello, World!" << std::endl;
  return 0;
}
```
##### Good resources

These are hard to come by for modern C++!

* [Effective Modern C++ (book)](https://www.amazon.com/Effective-Modern-Specific-Ways-Improve/dp/1491903996)
* [Everything else](https://github.com/fffaraz/awesome-cpp)

#### Rust

Rust is a relatively new systems language that is gaining quite some traction. It was designed by Mozilla and is contributed to by the community. It has won the "most loved programming language" spot in the Developer Survey for 3 years in a row.

Since Rust is written 'from the ground-up' (somewhat) with no strong backwards compatibility requirements, it has had the opportunity to implement many aspects in a cleaner, well-thought-out manner. Even so, every design decision must come with trade-offs.

The big focus of Rust is on providing memory safety while maintaining high performance. It is not intended to be a complete C or C++ replacement, however it operates in some overlapping fields. Rust is much more similar to C++ than C in specs and philosophy.

##### Displaying 'Hello, World!'
```
fn main()
{
  println!("Hello, World!");
}
```

##### Where it's used

It is unclear what marketshare Rust will exactly take, but it aims to infiltrate many of the same fields as C++. At the moment it has not been strongly developed for embedded systems or games.

* Web browsers (Mozilla invented the damn language)
* JavaScript engine programming
* Systems programming
* Embedded systems (once rust-embedded is further developed)
* Node.js modules
* WebAssembly programming

Rust is not currently great for GUI nor game development.

*Note: Since Rust is so new, there are not many jobs for it. Instead, there are job listings for C++ developers with a little Rust experience, since the languages are somewhat similar and some companies are refactoring C++ code to Rust.*

##### Good resources

* [The website itself](https://www.rust-lang.org/)

### Application languages

Application languages provide a platform on which to build applications. If you want to build a GUI or make an App, these languages are designed for it. They generally have some overhead and 'bloat', compared to system languages, to provide this platform/convenience.

#### Java

##### Displaying 'Hello, World!'
```
public class HelloWorld
{
  public static void main(String args[])
  {
    System.out.println("Hello, World!");
  }
}
```
#### C#

##### Displaying 'Hello, World!'
```
using System;
					
public class Program
{
  public static void Main()
  {
    Console.WriteLine("Hello, World!");
  }
}
```

### Scripting languages

Scripting languages have the goal of **making something work with as little code as possible**. Whereas system languages are meant to be fast for the computer, scripting languages are meant to be fast for the developer. 

For the same reason, scripting languages are arguably the simplest to learn and use, because they are designed specifically for that. The convenience of quick functionality and ease-of-use results in poor relative performance.

But that does not mean that scripting languages are *bad* to use. In many applications, you do not need the speed of a system language. If you just want to automate a task or parse some text, scripting is the way to go. The introduced complexity of lower-level languages make the applications more *bug-prone* (it's more complex than that, but in general: less lines ~= less bugs), *harder to maintain*, and require more *time-investment*, so it is often suggested to use a higher-level language when you can.

#### Python

#### JavaScript

#### Perl

#### IDL

#### R

### Domain-specific languages

These languages were built specifically for a main purpose. In comparison, scripting languages are meant to be easy-to-use, but they do not have a specific purpose.

#### Fortran

Built for math.

#### PHP

Built for generating web pages.
