## Preprocessor Keywords
In addition to the exclamation mark (!) there is another symbol with special meaning in LuaPreprocess: the at sign (@).
It's used as prefix for special preprocessor keywords that do different things.
Right now there's only one keyword: `@insert`.

### @insert
`@insert pathToFile`

This keyword inserts the contents of another file as-is in-place before the metaprogram runs.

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
local version = !( @insert "appVersion.txt" )
print(version)

-- yellFunction.lua
local function yell(text)
	print(text:upper().."!!!")
end

-- appVersion.txt
"1.2.3"
```
