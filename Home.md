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
