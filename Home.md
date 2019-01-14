Because Lua is an extension language, **frequently embedded in an application**, it cannot simply crash or exit when an error happens. Instead, whenever an error occurs, Lua ends the current chunk and returns to the application.

***

* Title:	Programming in Lua : 8.2
  * Url:	https://www.lua.org/pil/8.2.html

The standard implementation offers this support for Windows (DLL), Linux, FreeBSD, Solaris, and some other Unix implementations. It should not be difficult to extend this facility to other platforms; check your distribution. (To check it, run `print(loadlib())` from the Lua prompt and see the result. If it complains about bad arguments, then you have dynamic linking facility. Otherwise, the error message indicates that this facility is not supported or not installed.)


***

`require` is the preferred function in Lua for loading libraries.

***

### select
````
print(string.find("hello hello", " hel")) --> 6  9
print(select(1, string.find("hello hello", " hel"))) --> 6
print(select(2, string.find("hello hello", " hel"))) --> 9
````
````
6	9
6	9
9
````
***

### Local Variables and Blocks
```
a = 20
b = 30
c = 20
do
    local a2 = 2 * a
    local d = math.sqrt(b ^ 2 - 4 * a * c)
    x1 = (-b + d) / a2
    x2 = (-b - d) / a2
end -- scope of `a2' and `d' ends here
print(x1, x2)
```
```
-nan(ind)	-nan(ind)
```
***

* Title:	Lua (programming language) - Wikipedia
  * Url:	https://en.wikipedia.org/wiki/Lua_(programming_language)
