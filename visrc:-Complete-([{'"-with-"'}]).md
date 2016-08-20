Inside of the `vis.events.win_open` function:

``` lua
	-- Autopairs - complete (, {, [, ', " with matching ), }, ], ', "
	vis:command('map! insert "("   "<C-v>u0028)<Left>"')
	vis:command('map! insert "["   "<C-v>u005b]<Left>"')
	vis:command('map! insert "{"   "<C-v>u007b}<Left>"')
	vis:command('map! insert "\'"  "<C-v>u0027<C-v>u0027<Left>"')
	vis:command('map! insert "\\"" "<C-v>u0022<C-v>u0022<Left>"')

```

The `<C-v>u00**` are required, because you can not map some character to something with this chars, it would be recursive.

There is one escaping for the `'` at the lua level, and two escaping for the `"`: one to escape the backslash, and another to escape the `"`.

This will add the paired characters, but not delete them.