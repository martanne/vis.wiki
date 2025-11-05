# Configuration

Vis uses lua for its configuration, specifically a file called `visrc.lua` which must reside in its package.path directory or you can set `VIS_PATH` to point to your configuration directory.

The file in question usually is `$VIS_PATH/visrc.lua` or `$HOME/.config/vis/visrc.lua`

If you are unsure where it is located launch vis and run

```
:help Lua paths
```

A default `visrc.lua` is offered in your vis installation directory, copy it to your `$HOME`

this should be either `/usr/local/share/vis` or `/usr/share/vis` (or wherever you found it in :help)

```
mkdir ~/.config/vis
cp /usr/local/share/vis/visrc.lua $HOME/.config/vis/visrc.lua
```

The file contents are explanatory

```
-- load standard vis module, providing parts of the Lua API, sets _G.vis
require('vis')

vis.events.subscribe(vis.events.INIT, function()
	-- Your global configuration options
end)

vis.events.subscribe(vis.events.WIN_OPEN, function(win)
	-- Your per window configuration options e.g.
	-- vis:command('set number')
end)

```

For further information see the [lua api](https://martanne.github.io/vis/doc/)

It is recommended that you install and add [vis-plugins](https://github.com/erf/vis-plugins) to your visrc.lua, See [Plugins](Plugins).