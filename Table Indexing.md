A table is a lua value that can store values in specific keys. The act of getting a value from a table using a key is called "indexing".

# Initialize Table
A table can be created using curly brackets.
```lua
local t={}
```

# Generic Indexing
`table[key]` is the way to index a table. You can either get what is currently at that key, or assign a value to that key. There is no limitation to what can be used as keys or values in a table. If you index a table with an unknown key, it will return `nil`. You can also use variables as a key to index a table using this method.
```lua
local v=6
t[2]="number key, string value"
t["string key, table value"]={}
t[false]=true
t[v]="ree"

print(t[2]) --> "number key, string value"
print(t["reeee"]) --> nil
print(t["string key, table value"]) --> table 3be7a8
```

# String Indexing Shorthand
If that seems like a lot of work to index by a string, yes it is.<br>
`table.key` is the shorthand for indexing a table with a string. This has very specific restrictions for what the string can contain.
- Cannot start with a number (`t.2fort` will not work. Use `[]` indexing, or use a different string)
- Cannot contain spaces, periods, or other special characters
- Cannot be Lua Keywords (true, false, local, function)
```lua
t.name = "Katt"
t.age = -1
t.gender = t.name
t.underscores_are_allowed=true
```

# Initialize Table with Values
You can assign values to keys when the table is initialized. Each key-value pair must be separated by a comma (`,`)<br>
```lua
local a={
  [false]=1,
  ["string with spaces"]="string",
  [v]={
    ["a"]=1,
    ["b"]=2
  },

  --string shorthand rules still apply. This is equivalent to `["life"]=42,`
  life=42,
}
```

If you do not specify an index, the provided values will automatically be assigned a numeric index, starting at `1`. This is how arrays are handled in lua, just a table that acts as an array. A table array if you will. Unlike other languages, lua arrays begin indexing at `1` and functions that take in an array expect the first element at `1`.
```lua
local array={
  42,         --[1] = 42,
  36,         --[2] = 36,
  1024,       --[3] = 1024,
  1,          --[4] = 1,
  "string",   --[5] = "string",
  v,          --[6] = v,
  t           --[7] = t
}
--newlines are ignored, as with everything in lua
local array2={42,36,1024,1,"string",v,t}
```

# Object Oriented Method Indexing
There is one more way to index a table. Many of the functions in Figura take in the object that called said function as the first parameter. This is because every object of the same type has the exact same functions. This is done via `table:key()`.<br>
```lua
local posA=player:getPos()

local posB=player.getPos(player)
```
