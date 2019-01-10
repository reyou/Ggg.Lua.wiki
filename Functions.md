Functions used by a Lua program can be defined **both in Lua and in C **(or in any other language used by the host application). For instance, all library functions are written in C; but this fact has no relevance to Lua programmers. When calling a function, **there is no difference between functions defined in Lua and functions defined in C**.

* Title:	Programming in Lua : 2.6
  * Url:	https://www.lua.org/pil/2.6.html

Functions are **first-class values in Lua**. That means that **functions can be stored in variables, passed as arguments to other functions, and returned as results**. Such facilities give great flexibility to the language: A program may redefine a function to add new functionality, or simply erase a function to create a secure environment when running a piece of untrusted code (such as code received through a network). Moreover, Lua offers **good support for functional programming**, including **nested functions with proper lexical scoping**; just wait. Finally, first-class functions play a key role in Lua's object-oriented facilities.



