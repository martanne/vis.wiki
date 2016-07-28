There are already multiple `visrc.lua` on github from users dotfiles.  They can be found easily by searching for `[vis.events.win_open](https://github.com/search?q=vis.events.win_open&type=Code)`, as it is required to bind keys.

The [default `visrc.lua`](https://github.com/martanne/vis/blob/master/visrc.lua) can be used as a minimal configuration file to add to.

If it starts to be complex, it can be split into multiple files, sourcing the other files from the `visrc.lua`:

```lua
require('vis')
require('modulename')

[...]
```

With a `modulename.lua` being in the same directory as the visrc.lua

This can also be useful to create and manage [extensions](https://github.com/martanne/vis/wiki/extensions)