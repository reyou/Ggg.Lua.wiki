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
