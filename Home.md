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
