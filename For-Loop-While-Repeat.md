### repeat
```
i = 1
a = {"hello", "hello", "hello", "qqq", ""}
-- print the first non-empty line
repeat
    line = a[i]
    i = i + 1
    print(line)
until line ~= "hello"
print("*********************")
print("done here")
```
```
hello
hello
hello
qqq
*********************
done here
```

***

### While
```
a = {true, true, true}
local i = 1
while a[i] do
    print(a[i])
    i = i + 1
end
```

***

```
x = 10
local i = 1 -- local to the chunk
while i <= x do
    local x = i * 2 -- local to the while body
    print(x) --> 2, 4, 6, 8, ...
    i = i + 1
end
```

***
```
local i = 1
a = {true, true, true, true}
while a[i] do
    if a[i] == v then
        break
    end
    print("value of i " .. i)
    i = i + 1
end
```
```
value of i 1
value of i 2
value of i 3
value of i 4
```
***

### for

```
exp1 = 1
exp2 = 10
exp3 = 2
qqq = 0
for var = exp1, exp2, exp3 do
    qqq = qqq + exp3
    print(qqq)
end
```
```
2
4
6
8
10
```
***

```
a = {} -- empty table
-- create 1000 new entries
for i = 1, 1000 do
    a[i] = i * 2
end
print(a[9]) --> 18
a["x"] = 10
print(a["x"]) --> 10
print(a["y"]) --> nil
```
```
18
intro.lua:6
10
intro.lua:8
nil
intro.lua:9
```

***
```
a = {} -- empty table
-- create 1000 new entries
for i = 1, 1000 do
    a[i] = i * 2
end
print(a[9]) --> 18
a.x = 10 -- same as a["x"] = 10
print(a.x) -- same as print(a["x"])
print(a.y) -- same as print(a["y"])
```
***
```
function f(x)
    return 10
end
for i = 1, f(x) do
    print(i)
end
print("***********************")
for i = 10, 1, -1 do
    print(i)
end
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
***********************
10
9
8
7
6
5
4
3
2
1
```
***
```
a = {"qqq", "www", "eee", "rrr"}

-- print all values of array `a'
for i, v in ipairs(a) do
    print(v)
end
-- print all keys of table `t'
for k in pairs(a) do
    print(k)
end
```
```
qqq
www
eee
rrr
1
2
3
4
```
***
