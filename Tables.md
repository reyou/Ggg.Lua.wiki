* Title:	Programming in Lua : 2.5
  * Url:	https://www.lua.org/pil/2.5.html

The table type implements **associative arrays**. An associative array is an **array that can be indexed not only with numbers, but also with strings or any other value of the language**, except **nil**. Moreover, tables have **no fixed size**; you can add **as many elements as you want** to a table dynamically. 

**Tables are the** main (in fact, **the only**) **data structuring mechanism** in Lua, and a powerful one. 

We use tables to represent ordinary **arrays, symbol tables, sets, records, queues, and other data structures**, in a simple, uniform, and efficient way. Lua uses tables to represent packages as well. 

When we write `io.read`, we mean "the read entry from the io package". For Lua, that means "index the table io using the string "read" as the key".


