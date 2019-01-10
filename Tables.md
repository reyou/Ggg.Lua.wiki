### sort
````
network = {
    {name = "grauna", IP = "210.26.30.34"},
    {name = "arraial", IP = "210.26.30.23"},
    {name = "lua", IP = "210.26.23.12"},
    {name = "derain", IP = "210.26.23.20"}
}
table.sort(
    network,
    function(a, b)
        return (a.name > b.name)
    end
)
for i, item in ipairs(network) do
    print("i:", i)
    print("type:", type(item))
    print(item.name, item.IP)
    print()
end
````
````
i:	1
type:	table
lua	210.26.23.12

i:	2
type:	table
grauna	210.26.30.34

i:	3
type:	table
derain	210.26.23.20

i:	4
type:	table
arraial	210.26.30.23
````
***

### unpack
```
print(table.unpack {10, 20, 30}) --> 10   20   30
a, b = table.unpack {10, 20, 30} -- a=10, b=20, 30 is discarded
print(a)
print(b)
```
```
10	20	30
10
20
```
***

For those that really want their arrays starting at 0, it is not difficult to write the following:
```
    days = {[0]="Sunday", "Monday", "Tuesday", "Wednesday",
            "Thursday", "Friday", "Saturday"}
```
***

The constructor
```
    {x=0, y=0}
```
is equivalent to
```
    {["x"]=0, ["y"]=0}
```
and the constructor
```
    {"red", "green", "blue"}
```
is equivalent to
```
    {[1]="red", [2]="green", [3]="blue"}
```
***

* Title:	Programming in Lua : 2.5
  * Url:	https://www.lua.org/pil/2.5.html

The table type implements **associative arrays**. An associative array is an **array that can be indexed not only with numbers, but also with strings or any other value of the language**, except **nil**. Moreover, tables have **no fixed size**; you can add **as many elements as you want** to a table dynamically. 

**Tables are the** main (in fact, **the only**) **data structuring mechanism** in Lua, and a powerful one. 

We use tables to represent ordinary **arrays, symbol tables, sets, records, queues, and other data structures**, in a simple, uniform, and efficient way. Lua uses tables to represent packages as well. 

When we write `io.read`, we mean "the read entry from the io package". For Lua, that means "index the table io using the string "read" as the key".

```
-- read 10 lines storing them in a table
a = {}
for i = 1, 10 do
    a[i] = "intro" .. i
end
-- print the lines
for i, line in ipairs(a) do
    print(i .. " " .. line)
end
```
```
1 intro1
intro.lua:8
2 intro2
intro.lua:8
3 intro3
intro.lua:8
4 intro4
intro.lua:8
5 intro5
intro.lua:8
6 intro6
intro.lua:8
7 intro7
intro.lua:8
8 intro8
intro.lua:8
9 intro9
intro.lua:8
10 intro10
```

***
```
i = 10
j = "10"
k = "+10"
a = {}
a[i] = "one value"
a[j] = "another value"
a[k] = "yet another value"
print(a[j]) --> another value
print(a[k]) --> yet another value
print(a[tonumber(j)]) --> one value
print(a[tonumber(k)]) --> one value
```
```
another value
intro.lua:8
yet another value
intro.lua:9
one value
intro.lua:10
one value
```

***

### Linked List
```
tab = {
    math.sin(1),
    math.sin(2),
    math.sin(3),
    math.sin(4),
    math.sin(5),
    math.sin(6),
    math.sin(7),
    math.sin(8)
}
list = nil
for i, line in ipairs(tab) do
    list = {next = list, value = line}
end
l = list
while l do
    print(l.value)
    l = l.next
end
```
```
0.98935824662338
0.65698659871879
-0.27941549819893
-0.95892427466314
-0.75680249530793
0.14112000805987
0.90929742682568
0.8414709848079
```