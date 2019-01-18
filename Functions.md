### Recursive
```
function recursive(input)
    if (input == 0) then
        return
    end
    recursive(input - 1)
    print(input)
end

recursive(10)
```
```
1
2
3
4
5
6
7
8
9
10
```

***

### Non-Global Functions
````
Lib = {}
function Lib.foo(x, y)
    return x + y
end
function Lib.goo(x, y)
    return x - y
end

print(Lib.foo(10, 29))
````
***

### Sandboxes

* Title:	Programming in Lua : 6.1
  * Url:	https://www.lua.org/pil/6.1.html

What makes this example nice is that, after that redefinition, there is no way for the program to call the unrestricted open, except through the new, restricted version. It keeps the insecure version as a private variable in a closure, inaccessible from the outside. With this facility, you can build **Lua sandboxes** in Lua itself, with the usual benefit: flexibility. Instead of a one-size-fits-all solution, Lua offers you a meta-mechanism, so that you can tailor your environment for your specific security needs.
````
do
    local oldOpen = io.open
    io.open = function(filename, mode)
        if access_OK(filename, mode) then
            return oldOpen(filename, mode)
        else
            return nil, "access denied"
        end
    end
end
````
***

### Closures
````
names = {"Peter", "Paul", "Mary"}
grades = {Mary = 10, Paul = 7, Peter = 8}
table.sort(
    names,
    function(n1, n2)
        return grades[n1] > grades[n2] -- compare the grades
    end
)
for i, val in ipairs(names) do
    print(val, grades[val])
end
````
````
Mary	10
Peter	8
Paul	7
````
***

### Examples
```
function maximum(a)
    local mi = 1 -- maximum index
    local m = a[mi] -- maximum value
    for i, val in ipairs(a) do
        if val > m then
            mi = i
            m = val
        end
    end
    return m, mi
end
max, index = maximum({8, 10, 23, 12, 5})
print(max, index) --> 23   3
```
```
10	20	30
10
20
```
***

Functions used by a Lua program can be defined **both in Lua and in C **(or in any other language used by the host application). For instance, all library functions are written in C; but this fact has no relevance to Lua programmers. When calling a function, **there is no difference between functions defined in Lua and functions defined in C**.

* Title:	Programming in Lua : 2.6
  * Url:	https://www.lua.org/pil/2.6.html

Functions are **first-class values in Lua**. That means that **functions can be stored in variables, passed as arguments to other functions, and returned as results**. Such facilities give great flexibility to the language: A program may redefine a function to add new functionality, or simply erase a function to create a secure environment when running a piece of untrusted code (such as code received through a network). Moreover, Lua offers **good support for functional programming**, including **nested functions with proper lexical scoping**; just wait. Finally, first-class functions play a key role in Lua's object-oriented facilities.



