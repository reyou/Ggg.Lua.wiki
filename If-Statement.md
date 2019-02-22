* Title:	Programming in Lua : 4.3.1
  * Url:	https://www.lua.org/pil/4.3.1.html

```
i = 30
if i > 20 then
    local x  -- local to the "then" body
    x = 20
    print(x + 2)
else
    print(x) --> 10  (the global one)
end
```

***
