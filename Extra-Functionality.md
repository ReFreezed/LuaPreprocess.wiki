**Note: The documentation has moved to the [LuaPreprocess website](http://luapreprocess.refreezed.com/docs/).**
**Information here may be out of date!**



- [Preprocessor Keywords](#preprocessor-keywords)
- [Backtick Strings](#backtick-strings)

---



## Preprocessor Keywords

In addition to the exclamation mark (!) there is another symbol with special meaning in LuaPreprocess: the at sign (@).
It's used as prefix for a few special preprocessor keywords that do different things.

- [@file](#file)
- [@insert](#insert)
- [@line](#line)


### @file

<small>[v1.11]</small>
Inserts the path to the current file as a string literal.

```lua
print("Current file: "..@file)
```


### @insert

This keyword has two variants.

#### @insert "name"

<small>[v1.10]</small>
This variant inserts a *resource* as-is in-place before the metaprogram runs (the resource being a Lua code string from somewhere).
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
print(versionText) -- Version: 1.2.3

-- yellFunction.lua
local function yell(text)
	print(text:upper().."!!!")
end

-- appVersion.txt
"1.2.3"
```

<small>[v1.13]</small>
`@insert` can also be written more compactly as `@@`:

```lua
@@"yellFunction.lua"
```

#### @insert func()

<small>[v1.13]</small>
This variant outputs the result returned from a function `func()` defined in the metaprogram (like `!!(func())`)
except all arguments are converted to individual strings containing the apparent Lua code before the call.
(This is similar to how macros work in C/C++.)

```lua
-- Define a better assert function.

!(
local DEBUG = true

local function ASSERT(conditionCode, messageCode)
	if not DEBUG then
		-- Make ASSERT() calls do nothing if we're not in debug mode.
		return ""
	end
	if not messageCode then
		messageCode = string.format("%q", "Assertion failed: "..conditionCode)
	end
	return "if not ("..conditionCode..") then error("..messageCode..") end"
end
)

local text = "Herzlich willkommen!"
@insert ASSERT(#text < 15, "Text is too long: "..text)

-- Output:
local text = "Herzlich willkommen!"
if not (#text < 15) then error("Text is too long: "..text) end
```

`@insert` can also be written more compactly as `@@`:

```lua
@@ASSERT(#text < 15, "Text is too long: "..text)
```


### @line

<small>[v1.11]</small>
Inserts the current line number as an integer numeral.

```lua
print("Current line: "..@line)
```



## Backtick Strings

The [backtickStrings parameter](API#processfile) (or [--backtickstrings option](Command-Line#--backtickstrings)) enables the backtick (\`) to be used as string literal delimiters.
Backtick strings don't interpret any escape sequences and can't contain other backticks.

This feature can be nice for strings that contain Lua code and you want your text editor to apply normal syntax highlighting to the string contents. Example:

```lua
!local DOUBLE_X = `
	x = x*2
`
local x = 1
!!(DOUBLE_X)
!!(DOUBLE_X)
print(x) -- 4
```


