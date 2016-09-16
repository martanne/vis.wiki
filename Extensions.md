As vis uses the lua programming language for extension, there is no need for a [plugin manager](https://github.com/martanne/vis/issues/331) as for vim: lua provides everything needed.


Writing an extension
--------------------

With recent versions of lua, the function `require('modulename')` can load `modulename.lua` in the vis lua directory (like `~/.config/vis/`).

Then, to write an extension, nothing is required, just write the code on a single lua file.


Installing an extension
-----------------------

To install an extension, download the file in `~/.config/lua/` and add the following to `~/.config/vis/visrc.lua`:

```lua
require('vis')
require('<name>')

vis.events.win_open = function (win)
    ...

    -- Plugins
    vis:map(vis.MODE_NORMAL, 'g/', <function>)
end
```

With `<name>` being by the extension file name with the `.lua` extension removed.
With `<function>` a function of the module to bind to a key.

It is better to have `require('vis')` before the other require as it ensure that all vis functions are accessible from the extension files.


Available extensions
--------------------

### Swiper

Jump to a line by selecting it with vis-menu.

```lua
#!/usr/bin/env lua

require 'vis'

function swiper ()
	local p = io.popen([[
stty="$(stty -g)"
stty sane
expand "]] .. vis.win.file.name or '' .. [[" | while read -r line
do
	nl="$((nl + 1))"
	printf '%6s %s \n' "$nl" "$line"
done | vis-menu -l 10 | sed -r 's/ *([0-9]*).*/\1/'
stty "$stty"
		]], 'r')

	vis:feedkeys(p:read('*a') .. 'gg<C-l>')
	p:close()
end
```
If you have written an extension for vis, you can share it on the list above.
