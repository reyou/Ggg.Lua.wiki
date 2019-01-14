Despite its name, the error message does not have to be a string. Any Lua value that you pass to error will be returned by pcall:
````
    local status, err = pcall(function () error({code=121}) end)
    print(err.code)  -->  121
````
**These mechanisms provide all we need to do exception handling in Lua**. We throw an exception with error and catch it with pcall. The error message identifies the kind or error.

***

````
local file, msg
    repeat
      print "enter a file name:"
      local name = io.read()
      if not name then return end   -- no input
      file, msg = io.open(name, "r")
      if not file then print(msg) end
    until file
````
If you **do not want to handle such situations**, but still want to play safe, you simply use assert to guard the operation:
````   
 file = assert(io.open(name, "r"))
````
This is a typical Lua idiom: **If io.open fails, assert will raise an error.**
````
    file = assert(io.open("no-file", "r"))
      --> stdin:1: no-file: No such file or directory
````
Notice how the error message, which is the second result from `io.open`, goes as the second argument to assert.