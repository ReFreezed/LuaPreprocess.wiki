## Preprocessor Keywords
In addition to the exclamation mark (!) there is another symbol with special meaning in LuaPreprocess: the at sign (@).
It's used as prefix for special preprocessor keywords that do different things.

- [@file](#file)
- [@insert](#insert)
- [@line](#line)



### @file
`@file`

Inserts the path to the current file as a string literal.

```lua
print("Current file: "..@file)
```



### @insert
`@insert name`

This keyword inserts a *resource* as-is in-place before the metaprogram runs (the resource being a Lua string from somewhere).
By default, `name` is a path to a file to be inserted but this behavior can be changed by defining `params.onInsert()`
when calling [processFile()](API#processfile) or [processString()](API#processstring)
(or by handling the ["insert"](Command-Line#insert) message in the message handler in the command line program).

```lua
-- script.lua
local one = 1
@insert "partialScript.lua"
print(one + two)

-- partialScript.lua
local two = !( 1+1 )
```

The keyword can also appear in the metaprogram anywhere.

```lua
-- script.lua
!(
@insert "yellFunction.lua"
yell("aaargh")
)
local versionText = !( "Version: " .. @insert "appVersion.txt" )
print(versionText)

-- yellFunction.lua
local function yell(text)
	print(text:upper().."!!!")
end

-- appVersion.txt
"1.2.3"
```



### @line
`@line`

Inserts the current line number as an integer number literal.

```lua
print("Current line: "..@line)
```


